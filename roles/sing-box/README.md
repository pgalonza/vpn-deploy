# sing-box role (NaiveProxy)

Deploys [sing-box](https://github.com/SagerNet/sing-box) in Docker with a single
NaiveProxy inbound (`type: naive`) protected by a Let's Encrypt certificate
issued through sing-box's built-in ACME provider.

- A domain pointing at the server and a valid TLS certificate are **required**.
  There is no certificate-less mode comparable to Xray REALITY.
- The role runs one container, one JSON config, a controller-side state file
  and per-client artifacts, following the same structure as the `xray` role.
- Client credentials are persisted in the state file on the controller.
- The official `ghcr.io/sagernet/sing-box` image is built with `with_acme`,
  `with_quic` and `with_naive_outbound`, so no custom image is needed.

## Requirements

- Target host: AlmaLinux 9 (or another RHEL 9 clone) with Docker and Docker
  Compose v2.
- Collections: `community.docker`, `ansible.posix`.
- A domain name (for example `vpn.example.com`) whose A/AAAA record points to
  the server.
- For the default HTTP-01 challenge, port `80/tcp` must be reachable from the
  internet. The proxy port (default `443/tcp`) must be reachable from clients.
- Port `443` must not already be taken by another service (for example Xray).
  Use `singbox_port` to move the proxy, but keep in mind that HTTP-01 always
  needs port 80.

## Tags

| Tag | What it runs |
|---|---|
| `sing-box` | Full deployment: secrets, deploy, artifacts |

## Variables

| Variable | Default | Description |
|---|---|---|
| `singbox_image` | `ghcr.io/sagernet/sing-box` | Image repository |
| `singbox_image_tag` | `v1.14.5` | Pinned image tag |
| `singbox_container_name` | `sing-box` | Container name |
| `singbox_dir` | `sing-box` | Directory under `/home/{{ vpn_user }}` |
| `singbox_compose_dir` | `/home/{{ vpn_user }}/{{ singbox_dir }}` | Compose project directory |
| `singbox_port` | `443` | Public proxy port (TCP, plus UDP with QUIC) |
| `singbox_bind` | `0.0.0.0` | Bind address for published ports |
| `singbox_domain` | — | **Required.** Domain used for TLS and client links |
| `singbox_acme_email` | — | **Required.** ACME account e-mail |
| `singbox_acme_provider` | `letsencrypt` | `letsencrypt`, `zerossl` or a custom `https://` URL |
| `singbox_acme_challenge` | `http` | `http` (HTTP-01) or `dns` (DNS-01) |
| `singbox_acme_http_port` | `80` | Host port forwarded to container port 80 for HTTP-01 |
| `singbox_acme_dns01` | `{}` | DNS-01 provider settings (required when `challenge: dns`) |
| `singbox_acme_data_dir` | `/var/lib/sing-box` | ACME data path **inside** the container |
| `singbox_log_level` | `warn` | sing-box log level |
| `singbox_enable_quic` | `false` | Enable the UDP listener and publish the proxy UDP port (HTTP/3) |
| `singbox_quic_congestion_control` | `bbr` | QUIC congestion control algorithm |
| `singbox_users` | `phone`, `laptop` | Full list of `{ name, state?, username?, password? }` |
| `singbox_client_inbound_port` | `2080` | Local mixed inbound port in generated client configs |
| `singbox_state_file` | `local-files/singbox/<host>.yml` | Controller-side state (0600) |
| `singbox_artifacts_dir` | `local-files/singbox/<host>/` | Controller-side artifacts (0700) |
| `singbox_publish_artifacts` | `true` | Write artifacts on the controller |

Minimal per-host configuration:

```yaml
singbox_domain: vpn.example.com
singbox_acme_email: admin@example.com
singbox_users:
  - { name: phone }
  - { name: laptop }
```

If the host already runs Xray on 443, publish sing-box on another port:

```yaml
singbox_port: 8443
```

HTTP-01 still uses port 80, so the certificate can be issued normally. The
client links and configs will contain the custom port.

### DNS-01 challenge

```yaml
singbox_acme_challenge: dns
singbox_acme_dns01:
  provider: cloudflare
  api_token: "..."
```

When DNS-01 is configured, port 80 is not published. Supported providers are
those implemented by sing-box (`cloudflare`, `alidns`, `acmedns`). See
`local-files/docs/configuration/shared/dns01_challenge.md` in this repository.

## Usage

The role is applied from a playbook, for example:

```yaml
- name: sing-box (NaiveProxy)
  hosts: all
  become: true
  vars_files:
    - ./vars/project-vars.yml
  roles:
    - sing-box
```

Then run it with the `sing-box` tag:

```bash
ansible-playbook -i inventory.yml <playbook>.yml --tags sing-box
```

## Scenarios

### Add a user

Add an entry to `singbox_users` and run the role. A password is generated,
existing users stay untouched, `config.json` is updated, the container is
restarted, and the artifacts are rewritten.

### Revoke a user

Set `state: absent` on the user. The credentials are removed from
`config.json`, the client artifacts are deleted, and the state entry is kept,
so flipping back to `present` restores the same username and password.

Removing a user from `singbox_users` entirely also revokes it **and forgets
its credentials** on the next run. Use `state: absent` if you may want to
re-enable the user later.

### Rotate a password

Delete the `password` of that user from `local-files/singbox/<host>.yml`, then
run the role. A new password is generated while other users stay untouched.
Alternatively set an explicit `password:` in `singbox_users`.

### Change the domain

Update `singbox_domain`, point DNS at the server and run the role. A new
certificate is requested; the old account/certificate data stays in
`data/`. Client artifacts are regenerated.

### Move to another port

Change `singbox_port` and run the role. When the port is not 443, the role
disables the TLS-ALPN challenge and relies on HTTP-01.

## Artifacts

Written on the controller:

- `local-files/singbox/<host>.yml` — state (`0600`): domain, usernames,
  passwords, states.
- `local-files/singbox/<host>/links.txt` — `naive+https://` links (`0600`),
  plus `naive+quic://` links when QUIC is enabled.
- `local-files/singbox/<host>/client-<name>.json` — sing-box client config
  with a local mixed inbound on `127.0.0.1:2080` (`0600`).
- `local-files/singbox/<host>/naive-client-<name>.json` — config for the
  official NaiveProxy client (`0600`).

Artifacts of revoked or removed users are deleted automatically. Removing
`client-*.json` or `naive-client-*.json` files is also fine — they are
re-rendered on the next run.

`local-files/` is in `.gitignore`.

## Clients

| Client | NaiveProxy |
|---|---|
| SFA (Android), SFI (iOS), SFM (macOS), SFL (Linux) | Yes |
| NekoBox / Hiddify and other sing-box based clients | Depends on the build |
| v2rayNG | No (Xray-core) |
| OneXray | No (Xray-core) |
| Official NaiveProxy client | Yes (`naive-client-<name>.json`) |

`client-<name>.json` is a sing-box client profile. On desktop it can be used
with the sing-box CLI; on Linux, the official release binary for amd64/arm64
bundles `libcronet.so` and supports the naive outbound. Client applications
that import links can use `links.txt` (`naive+https://...`).

A `naive+quic://` link and `"quic": true` in the client config select HTTP/3
and require the server to run with `singbox_enable_quic: true`.

## Firewall note

Traffic published by Docker is DNATed and traverses `FORWARD`/`DOCKER-USER`,
not the host `INPUT` chain. Rules such as `nftables_allowed_tcp_dports` from
`pgalonza.linux.security` do **not** restrict the published sing-box ports.
Restrict access with the provider's security group or an explicit
`DOCKER-USER` rule.

Required ports:

- `{{ singbox_acme_http_port }}/tcp` — ACME HTTP-01 (default `80`);
- `{{ singbox_port }}/tcp` — NaiveProxy over HTTP/2;
- `{{ singbox_port }}/udp` — only with `singbox_enable_quic: true`.

## Implementation notes

- The container runs as root (the image's default), with `read_only`,
  `cap_drop: ALL`, `cap_add: NET_BIND_SERVICE` and `no-new-privileges`.
  `config/config.json` is `0600 root:root`; `data/` is `0700 root:root` and
  must stay writable because ACME stores account and certificate state there.
- `data_directory` in the ACME provider is the path inside the container
  (`/var/lib/sing-box`), not the host path.
- When QUIC is disabled, the inbound explicitly sets `"network": "tcp"`.
  Without this, the naive inbound would also listen on UDP.
- The configuration is validated with a one-off container before
  `docker compose up`: `sing-box check -c /etc/sing-box/config.json`
  (also used as the healthcheck).
- On the first start the container requests the certificate from the ACME
  provider. This can take a few seconds; watch the container logs if the
  first connection fails. The certificate and ACME account are kept in
  `data/` and survive container restarts.
- Passwords are generated with Ansible's `password` lookup
  (32 hex characters) to stay safe inside `naive+https://` links.
- The inbound requires at least one active user; revoking every user is
  rejected by an assertion.
- NaiveProxy server compatibility with the official NaiveProxy client should
  be confirmed in a pilot. If it fails, the fallback is Caddy with
  `forwardproxy`.

## Out of scope (v1)

- Caddy/HAProxy frontend and application fronting.
- External certificate files (`certificate_path`/`key_path`).
- Multi-protocol server (REALITY + Naive + AnyTLS/Hysteria2).
- CDN, monitoring and Clash API.
