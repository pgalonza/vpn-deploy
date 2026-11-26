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
- `openssl` on the target host is used by the optional `xray-probe` and
  `xray-verify` checks.
- Port `443/tcp` must be reachable from clients; the port is published by
  Docker.

## Tags

| Tag | What it runs |
|---|---|
| `xray` | Full deployment: preflight, secrets, deploy, artifacts, healthcheck |
| `xray-probe` | Probe the REALITY destination (TLS 1.3 + ALPN `h2`) |
| `xray-verify` | Smoke-test the certificate served by the public endpoint |

`xray-probe` and `xray-verify` are tagged `never` and are not part of the
default run; invoke them explicitly with `--tags`.

## Variables

| Variable | Default | Description |
|---|---|---|
| `xray_image` | `ghcr.io/xtls/xray-core` | Image repository |
| `xray_image_tag` | `26.11.9` | Pinned image tag |
| `xray_container_name` | `xray` | Container name |
| `xray_dir` | `xray` | Directory under `/home/{{ vpn_user }}` |
| `xray_compose_dir` | `/home/{{ vpn_user }}/{{ xray_dir }}` | Compose project directory |
| `xray_port` | `443` | Public listening port |
| `xray_bind` | `0.0.0.0` | Bind address for the published port |
| `xray_public_host` | `ansible_host` | Host used in generated links |
| `xray_verify_host` | `xray_public_host` | Host used by the smoke test |
| `xray_log_level` | `warning` | Xray log level |
| `xray_access_log` | `false` | Enable the access log (tmpfs-backed) |
| `xray_block_bittorrent` | `true` | Route BitTorrent traffic to `blackhole` |
| `xray_reality_dest` | — | **Required.** e.g. `www.microsoft.com:443` |
| `xray_reality_server_names` | `[]` | **Required.** e.g. `["www.microsoft.com"]` |
| `xray_reality_spider_x` | `/` | `spiderX` value |
| `xray_clients` | `phone`, `laptop` | Full list of `{ name, state?, uuid?, short_id?, flow? }` |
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

A shortId is generated for every new client. Existing clients keep the
shortId stored in the state file, including an empty one.

## Usage

```bash
# Full deployment
ansible-playbook -i inventory.yml xray.yml

# Optional design-time checks
ansible-playbook -i inventory.yml xray.yml --tags xray-probe
ansible-playbook -i inventory.yml xray.yml --tags xray-verify
```

## Scenarios

### Add a client

Add an entry to `xray_clients` and run the playbook. The role generates a new
UUID and shortId, keeps existing clients untouched, updates `config.json` and
rewrites the artifacts.

### Revoke a client

Set `state: absent` on the client. The UUID is removed from `config.json` and
the client artifact is deleted, but the state entry is preserved, so flipping
back to `present` restores the same credentials.

Removing a client from `xray_clients` entirely also revokes it **and forgets
its credentials** on the next run. If you want to be able to re-enable the
client later, use `state: absent` instead.

### Rotate one client UUID

Delete the `uuid` (and optionally `short_id`) of that client from
`local-files/xray/<host>.yml`, then run the playbook. A new UUID/shortId is
generated while other clients stay untouched. Alternatively set an explicit
`uuid:` in `xray_clients`.

### Rotate the REALITY keypair

Delete `private_key` and `public_key` from `local-files/xray/<host>.yml`, then
run the playbook. All client links change. The state file is the only source of
the private key — back it up.

### Change the destination

Change `xray_reality_dest` and `xray_reality_server_names`, run
`--tags xray-probe` first. Existing client links only need updating if the SNI
changes.

## Artifacts

Written on the controller:

- `local-files/xray/<host>.yml` — state (`0600`): private/public key, clients.
- `local-files/xray/<host>/links.txt` — `vless://` links (`0600`).
- `local-files/xray/<host>/client-<name>.json` — Xray client config with a
  local SOCKS inbound on `127.0.0.1:10808` (`0600`).

Artifacts of revoked or removed clients are deleted automatically. Removing
`client-*.json` files from the artifacts directory is also fine (they are
re-rendered on the next run).

`local-files/` is in `.gitignore`.

## Firewall note

Traffic published by Docker is DNATed and traverses `FORWARD`/`DOCKER-USER`,
not the host `INPUT` chain. Rules such as `nftables_allowed_tcp_dports` from
`pgalonza.linux.security` do **not** restrict the published Xray port. Restrict
access with the provider's security group or an explicit `DOCKER-USER` rule.

## Network tuning

BBR is no longer applied by this role. It is part of `server-prepare.yml`:

```bash
ansible-playbook -i inventory.yml server-prepare.yml --tags tuning
```

## Notes and limitations

- REALITY is incompatible with mux, and `flow` must match on server and client.
- Only `xtls-rprx-vision` is valid for the pinned Xray version;
  `xtls-rprx-vision-udp443` is not supported.
- `config.json` contains the REALITY private key and is owned by the container
  UID with mode `0600`.
- `vision_tls`, mldsa65, ws/gRPC/XHTTP and CDN setups are out of scope for v1.
- The state file holds the REALITY private key. Losing it means rotating the
  keypair and re-issuing every client link.

## Migration from the previous role version

- `xray_profile`, `xray_allow_empty_short_id`, `xray_extra_short_ids`,
  `xray_private_key`, `xray_public_key`, `xray_rotate_clients`,
  `xray_rotate_private_key` and `xray_tune_bbr` are removed.
- Tags `xray-secrets`, `xray-deploy`, `xray-artifacts`, `xray-tune` and
  `xray-rotate` are removed. Use the full `xray` run, plus `xray-probe` and
  `xray-verify` for the optional checks.
- Clients present in the state file but missing from `xray_clients` are
  forgotten on the first run. Back up `local-files/xray/` or add them with
  `state: absent` before upgrading.
- The `short_ids` key in the state file is ignored and dropped on the next
  write.
