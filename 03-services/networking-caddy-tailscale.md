# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers four core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`192.168.1.102`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.

The architecture is layered. Pi-hole sits at the DNS layer, mapping every `.home` service to `192.168.1.2`. Caddy then inspects the `Host` header and proxies to the real backend — which may be on the same host, on `family_apps` (`192.168.1.10`), or through an SSH tunnel to ai-master.

A request to `http://raphael.home` flows:

> Client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

---

## 2. Configuration & Components

### DNS & Hosts

Pi-hole v6 is configured entirely via `pihole-FTL --config` commands in the Ansible playbook — no manual edits. Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Upstream DNS is set to Cloudflare resolvers via `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). Each `Host` header routes to a distinct backend:

| Hostname | Backend Target | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `192.168.1.10:8096` | None |
| `immich.home` | `192.168.1.10:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also proxies to `host.docker.internal:8080`. Only `raphael.home` is gated behind HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`).

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master (`192.168.1.102`). Caddy reaches it via `host.docker.internal:8090`, bridging the Docker container to the host-level tunnel.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac=set:rpi`. TFTP root is `/opt/infra/pxe`. Boot files are `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI), served from `192.168.1.2`.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

Pi-hole v6 is configured to load `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`.

---

## 3. Deployment & Wiring

### Packages

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by `maynard`:

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/` | Caddyfile + Docker volumes |
| `/opt/infra/caddy/data/` | Caddy data persistence |
| `/opt/infra/caddy/config/` | Caddy config persistence |
| `/opt/infra/pxe/` | PXE boot images (netboot.xyz) |

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Autossh tunnel (Raphael) | `8090` | HTTP |
| Jellyfin (family_apps) | `8096` | HTTP |
| Immich (family_apps) | `2283` | HTTP |
| TFTP (PXE boot) | `69` | TFTP |
| DNS (Pi-hole) | `53` | UDP/TCP |

### Playbook Execution

The playbook `pihole.yml` targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and defines key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

Tasks run in order: install packages → configure Pi-hole v6 (dnsmasq loading, upstreams, hosts) → deploy dnsmasq drop-ins → create directory structure → deploy Caddyfile → set up autossh tunnels. The dnsmasq drop-in tasks notify a handler to restart `pihole-FTL` on change.

The wiki planner watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml` to trigger documentation updates.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **P

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:14 PM EST.*
