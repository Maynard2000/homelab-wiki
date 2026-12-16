# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers four core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`ai-master.home`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.

The architecture is layered. Pi-hole sits at the DNS layer, mapping every `.home` service to `192.168.1.2`. Caddy then inspects the `Host` header and proxies to the real backend — which may be on the same host, on `family_apps` (`family-apps.home`), or through an SSH tunnel to ai-master.

A request to `http://raphael.home` flows:

> Client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

## 2. Configuration & Components

### DNS & Hosts

Pi-hole v6 is configured entirely via `pihole-FTL --config` commands in the Ansible playbook — no manual edits. The playbook first enables dnsmasq drop-in loading (`misc.etc_dnsmasq_d true`), then sets upstream DNS servers. Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |
| `kanban.home` | `192.168.1.2` |
| `kanban-dev.home` | `192.168.1.2` |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` record.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`, deployed by the playbook. It listens on port `80` and routes by hostname:

| Virtual Host | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The `host.docker.internal` address lets the Caddy container reach services running directly on the Pi-hole host.

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on ai-master. This is managed as a systemd service under the `maynard` user account. The tunnel is the bridge between Caddy's Docker network and the remote Raphael process.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures TFTP boot for netboot.xyz. It matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients, excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`), and serves images from `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override, ensuring the Raphael hostname resolves correctly even if Pi-hole's built-in DNS cache is stale.

### Installed Packages

The playbook installs four packages on the Pi-hole host: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook Execution

The entire stack is deployed via `pihole.yml`, an Ansible playbook targeting the `pihole` host group with `become: true`. It loads secrets from `../vars/secrets.yml` and uses these key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Task Sequence

1. **Install packages** — `apt` installs autossh, Docker, docker-compose, tailscale.
2. **Enable dnsmasq drop-ins** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — Ensures `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` exist with correct ownership.
6. **Deploy Caddyfile** — Writes `/opt/infra/caddy/Caddyfile` with all reverse proxy routes.
7. **Set up autossh tunnel** — Configures the `raphael-tunnel` systemd service forwarding port `8090`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin UI | `8080` | HTTP |
| Raphael tunnel (local) | `8090` | HTTP |
| Jellyfin (remote) | `8096` | HTTP |
| Immich (remote) | `2283` | HTTP |
| Wiki (remote) | `8080` | HTTP |
| TFTP (PXE boot) | `69` | TFTP |

### Key File Paths

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/Caddyfile` | Caddy reverse proxy config |
| `/opt/infra/caddy/data` | Caddy persistent data |
| `/opt/infra/pxe` | PXE boot images |
| `/etc/dn

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:54 PM EST.*
