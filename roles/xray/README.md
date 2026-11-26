# Xray role (VLESS + XTLS-Vision + REALITY)

Deploys [Xray-core](https://github.com/XTLS/Xray-core) in Docker with a single
VLESS inbound protected by REALITY and the `xtls-rprx-vision` flow.

- No domain or certificate is required on the server.
- Unauthenticated probes are forwarded to a real destination site and receive
  its genuine TLS 1.3 certificate.
- Client credentials (UUID per client) and the REALITY keypair are persisted in
  a local state file on the controller.

## Requirements

- Target host: AlmaLinux 9 (or another RHEL 9 clone) with Docker and Docker
  Compose v2.
- Collections: `community.docker`, `ansible.posix`.
- `openssl` on the target host is used by preflight/verify checks.
- Port `443/tcp` must be reachable from clients; the port is published by
  Docker.

## Tags

| Tag | What it runs |
|---|---|
| `xray` | The whole role |
| `xray-preflight` | Docker/image checks, REALITY destination probe |
| `xray-secrets` | State file, keypair, per-client UUID/shortId |
| `xray-deploy` | Directory, `config.json`, compose file, pull, up |
| `xray-tune` | `tcp_bbr` module + `fq`/`bbr` sysctl |
| `xray-artifacts` | `links.txt` and `client-<name>.json` on the controller |
| `xray-verify` | Healthcheck, config validation, REALITY fallback check |
| `xray-rotate` | preflight → secrets → deploy → artifacts → verify with rotation |

`xray-deploy`, `xray-artifacts` and `xray-verify` rely on facts produced by
`xray-secrets`. Run them either as part of the full role or after
`xray-secrets` in the same invocation.

## Variables

| Variable | Default | Description |
|---|---|---|
| `xray_image` | `ghcr.io/xtls/xray-core` | Image repository |
| `xray_image_tag` | `26.11.9` | Pinned image tag |
| `xray_container_name` | `xray` | Container name |
| `xray_dir` | `xray` | Directory under `/home/{{ vpn_user }}` |
| `xray_profile` | `reality_vision` | Only `reality_vision` is implemented |
| `xray_port` | `443` | Public listening port |
| `xray_bind` | `0.0.0.0` | Bind address for the published port |
| `xray_public_host` | `ansible_host` | Host used in generated links |
| `xray_verify_host` | `xray_public_host` | Host used by verify probes |
| `xray_log_level` | `warning` | Xray log level |
| `xray_access_log` | `false` | Enable the access log (tmpfs-backed) |
| `xray_block_bittorrent` | `true` | Route BitTorrent traffic to `blackhole` |
| `xray_tune_bbr` | `true` | Load `tcp_bbr` and set `fq`/`bbr` |
| `xray_reality_dest` | — | **Required.** e.g. `www.microsoft.com:443` |
| `xray_reality_server_names` | `[]` | **Required.** e.g. `["www.microsoft.com"]` |
| `xray_reality_spider_x` | `/` | `spiderX` value |
| `xray_allow_empty_short_id` | `true` | Use an empty shortId for new clients |
| `xray_extra_short_ids` | `[]` | Additional shortIds |
| `xray_clients` | `phone`, `laptop` | List of `{ name, state?, uuid?, short_id?, flow? }` |
| `xray_rotate_clients` | `[]` | Client names to re-generate UUIDs for |
| `xray_rotate_private_key` | `false` | Re-generate the X25519 keypair |
| `xray_private_key` / `xray_public_key` | — | Optional keypair override (both together) |
| `xray_state_file` | `local-files/xray/<host>.yml` | Controller-side state (0600) |
| `xray_artifacts_dir` | `local-files/xray/<host>/` | Controller-side artifacts (0700) |
| `xray_publish_artifacts` | `true` | Write artifacts on the controller |

Minimal per-host configuration:

```yaml
xray_reality_dest: "www.microsoft.com:443"
xray_reality_server_names:
  - www.microsoft.com
xray_clients:
  - { name: phone }
  - { name: laptop }
```

The destination must support TLS 1.3, ALPN `h2` and a valid certificate. The
role probes it in preflight and fails with the probe output otherwise.

## Usage

```bash
# Full deployment
ansible-playbook -i inventory.yml xray.yml

# Only preflight, or only artifacts
ansible-playbook -i inventory.yml xray.yml --tags xray-preflight
ansible-playbook -i inventory.yml xray.yml --tags xray-secrets,xray-artifacts
```

## Scenarios

### Add a client

Add an entry to `xray_clients` and run the playbook. The role generates a new
UUID, keeps existing clients untouched, updates `config.json` and rewrites the
artifacts.

### Revoke a client

Set `state: absent` on the client. The UUID is removed from `config.json`, the
client artifact is deleted, but the state entry is preserved, so flipping back
to `present` restores the same credentials. Removing a client from
`xray_clients` entirely also revokes it and deletes its artifact, while keeping
the state entry for later re-enablement.

### Rotate one client UUID

```bash
ansible-playbook -i inventory.yml xray.yml --tags xray-rotate \
  -e '{"xray_rotate_clients": ["phone"]}'
```

Only that client's UUID and artifacts change.

### Rotate the REALITY keypair

```bash
ansible-playbook -i inventory.yml xray.yml --tags xray-rotate \
  -e xray_rotate_private_key=true
```

All client links change. `xray_rotate_private_key` is one-shot: pass it with
`-e` rather than storing `true` in variables, otherwise every run rotates keys.
The state file is the only source of the private key — back it up.

### Change the destination

Change `xray_reality_dest` and `xray_reality_server_names`, then run preflight
first. Existing client links only need updating if the SNI changes.

## Artifacts

Written on the controller:

- `local-files/xray/<host>.yml` — state (`0600`): private/public key, clients.
- `local-files/xray/<host>/links.txt` — `vless://` links (`0600`).
- `local-files/xray/<host>/client-<name>.json` — Xray client config with a
  local SOCKS inbound on `127.0.0.1:10808` (`0600`).

`local-files/` is in `.gitignore`.

## Firewall note

Traffic published by Docker is DNATed and traverses `FORWARD`/`DOCKER-USER`,
not the host `INPUT` chain. Rules such as `nftables_allowed_tcp_dports` from
`pgalonza.linux.security` do **not** restrict the published Xray port. Restrict
access with the provider's security group or an explicit `DOCKER-USER` rule.

## Notes and limitations

- REALITY is incompatible with mux, and `flow` must match on server and client.
- Only `xtls-rprx-vision` is valid for the pinned Xray version;
  `xtls-rprx-vision-udp443` is not supported.
- `vision_tls`, mldsa65, ws/gRPC/XHTTP and CDN setups are out of scope for v1.
- The state file holds the REALITY private key. Losing it means rotating the
  keypair and re-issuing every client link.
