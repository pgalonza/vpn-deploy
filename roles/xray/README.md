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
- Port `443/tcp` must be reachable from clients; the port is published by
  Docker.

## Tags

| Tag | What it runs |
|---|---|
| `xray` | Full deployment: secrets, deploy, artifacts |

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
| `xray_log_level` | `warning` | Xray log level |
| `xray_access_log` | `false` | Enable the access log (tmpfs-backed) |
| `xray_block_bittorrent` | `true` | Route BitTorrent traffic to `blackhole` |
| `xray_reality_dest` | — | **Required.** e.g. `www.microsoft.com:443` |
| `xray_reality_server_names` | `[]` | **Required.** e.g. `["www.microsoft.com"]` |
| `xray_reality_spider_x` | `/` | `spiderX` value |
| `xray_clients` | `phone`, `laptop` | Full list of `{ name, state?, uuid?, short_id?, flow? }` |
| `xray_client_force_dns_through_proxy` | `true` | Route DNS reaching Xray via the VLESS outbound in `client.json` |
| `xray_client_dns_inbound` | `false` | Add a local `dokodemo-door` DNS listener to `client.json` |
| `xray_client_dns_inbound_port` | `5353` | Local DNS listener port |
| `xray_client_dns_server` | `1.1.1.1` | Upstream DNS server used by the DNS listener |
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

Change `xray_reality_dest` and `xray_reality_server_names`, then run the
playbook. Existing client links only need updating if the SNI changes.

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

## DNS leak protection (clients)

A `vless://` link cannot carry DNS settings, so DNS behaviour is configured in
the client application. The generated `client-<name>.json` already routes DNS
that reaches Xray through the VLESS outbound (`xray_client_force_dns_through_proxy`).
This only helps clients that import the JSON directly; GUI clients that import
the link must be configured in the app.

### v2rayNG (Android)

1. Import the link and enable VPN/TUN mode (not just a local SOCKS proxy).
2. Settings → DNS: set `1.1.1.1` (or a DoH URL if the version supports it).
3. Enable **Fake DNS** if available, so names are resolved on the server and no
   client-side DNS queries leave the device.
4. If the version offers "DNS through proxy"/DNS routing, enable it.
5. Do not enable LAN bypass if it lets DNS escape the tunnel.

### OneXray

Use the same settings: VPN/TUN mode, a custom DNS server, Fake DNS and
DNS-through-proxy where available. If OneXray can import a full JSON profile,
use `client-<name>.json` instead of the link — it already contains the DNS
routing rule.

### Optional local DNS listener

Set `xray_client_dns_inbound: true` to add a `dokodemo-door` listener on
`127.0.0.1:<xray_client_dns_inbound_port>` (default `5353`). On Linux/OpenWrt
the system resolver can then be pointed at it; queries are forwarded through
the tunnel to `xray_client_dns_server`.

### Verification

- On the server: `tcpdump -ni any udp port 53` — DNS from the client should
  arrive through the tunnel.
- On the client: check `https://1.1.1.1/help` or `dnsleaktest.com`; the resolver
  must not be the ISP's.
- If DNS still resolves locally, the app is resolving names itself — enable
  FakeDNS or DNS-through-proxy.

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
- `config/config.json` contains the REALITY private key. It is owned by
  `65532:65532` with mode `0640` so the non-root container user can read it.
  The whole `config/` directory is mounted read-only into the container, which
  overrides the image's `VOLUME` and prevents stale default configs from
  leaking in.
- `vision_tls`, mldsa65, ws/gRPC/XHTTP and CDN setups are out of scope for v1.
- The state file holds the REALITY private key. Losing it means rotating the
  keypair and re-issuing every client link.

## Migration from the previous role version

- `xray_profile`, `xray_allow_empty_short_id`, `xray_extra_short_ids`,
  `xray_private_key`, `xray_public_key`, `xray_rotate_clients`,
  `xray_rotate_private_key` and `xray_tune_bbr` are removed.
- Tags `xray-secrets`, `xray-deploy`, `xray-artifacts`, `xray-tune` and
  `xray-rotate` are removed. Use the full `xray` run.
- Clients present in the state file but missing from `xray_clients` are
  forgotten on the first run. Back up `local-files/xray/` or add them with
  `state: absent` before upgrading.
- The `short_ids` key in the state file is ignored and dropped on the next
  write.
- The rendered config moved from `config.json` in the compose directory to
  `config/config.json`. The `config/` directory is mounted into the container
  instead of the single file, so the image's anonymous config volume is no
  longer used. Recreate the service (or run `docker compose down -v` once) to
  drop the old anonymous volume.
