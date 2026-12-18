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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`.

### Caddy Reverse Proxy

Caddy runs as a Docker container with its Caddyfile deployed to `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by hostname:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` (auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is gated by HTTP basic auth (`basic_auth` directive with credentials from `secrets.yml`). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients. Excludes Raspberry Pi MAC addresses (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds a static DNS address for `raphael.home` → `192.168.1.2`.

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel user is `maynard`. This allows Caddy (running on pihole) to reach the Raphael runner via `host.docker.internal:8090`.

### Tailscale

Tailscale is installed via `apt` and provides encrypted mesh VPN access to the homelab from remote locations. It operates alongside the local LAN networking without interfering with DNS or proxy routing.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The entire stack is provisioned by a single Ansible playbook targeting the `pihole` host group with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Directory structure created under `/opt/infra/`:**

| Path | Purpose |
|---|---|
| `/opt/infra` | Root infra directory |
| `/opt/infra/caddy` | Caddyfile and config |
| `/opt/infra/caddy/data` | Caddy data volume |
| `/opt/infra/pxe` | TFTP root for PXE images |

All directories are owned by the `tunnel_user` (`maynard`).

**Key playbook tasks in order:**

1. Install packages via `apt`.
2. Enable Pi-hole v6 dnsmasq drop-in loading (`pihole-FTL --config misc.etc_dnsmasq_d true`).
3. Set upstream DNS servers to Cloudflare (`pihole-FTL --config dns.upstreams`).
4. Deploy dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`) — triggers handler to restart `pihole-FTL`.
5. Create `/opt/infra` directory structure.
6. Deploy Caddyfile to `/opt/infra/caddy/Caddyfile`.
7. Configure autossh tunnel for Raphael (port `8090`).

**Secrets:** The playbook loads `../vars/secrets.yml` for sensitive values including `raphael_auth_user` and `raphael_auth_hash` used in Caddy's basic auth.

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `80` | Caddy reverse proxy | HTTP |
| `69` | TFTP (PXE) | UDP |
| `8080` | Pi-hole web UI | HTTP |
| `8090` | Raphael tunnel | SSH |

### Variable Reference

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:48 PM EST.*
