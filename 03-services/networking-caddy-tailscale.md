# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers five core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`ai-master.home`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.
- **Kanban boards** — `kanban.home` and `kanban-dev.home` resolve through Pi-hole and are proxied via Caddy.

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

Each hostname also has a `.maynard-homelab.dev` variant (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). It defines these routes:

| Hostname | Proxies To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also proxies to `host.docker.internal:8080`. The `raphael.home` route is the only one gated by HTTP basic auth, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` through Tailscale to the Raphael web runner on `ai-master.home`. This is why Caddy proxies `raphael.home` to `host.docker.internal:8090` — the tunnel terminates on the Pi-hole host, and Docker reaches it via the host gateway.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac` tags. Boot files are served from TFTP root `/opt/infra/pxe`: `netboot.xyz.kpxe` for BIOS, `netboot.xyz.efi` for EFI.
- **`05-raphael-dns.conf`** — Adds a static address entry: `address=/raphael.home/192.168.1.2`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Directory Structure

The playbook ensures these directories exist under `/opt/infra`:

- `/opt/infra` — root infra directory
- `/opt/infra/caddy` — Caddyfile and config
- `/opt/infra/caddy/data` — Caddy data volume
- `/opt/infra/pxe` — TFTP boot images

All owned by `maynard:maynard`, mode `0755`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy reverse proxy | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | SSH → HTTP |
| Jellyfin (remote) | `8096` | HTTP |
| Immich (remote) | `2283` | HTTP |
| Wiki (remote) | `8080` | HTTP |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler to apply DNS configuration immediately.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a minimal file-transfer protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current PCs. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface on older PCs. |
| **MAC** | Media Access Control address — a unique hardware identifier burned into a network interface. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:52 PM EST.*
