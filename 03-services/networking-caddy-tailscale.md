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

Each hostname also has a `.maynard-homelab.dev` variant for external access.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by hostname:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is the only one gated by **basic auth** (`basic_auth` directive with credentials from `secrets.yml`). All other routes are open on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac=set:rpi`. Boot files (`netboot.xyz.kpxe`, `netboot.xyz.efi`) are served via TFTP from `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account and is managed as a systemd service.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook

The entire stack is deployed via `pihole.yml`, an Ansible playbook targeting the `pihole` host group with `become: true`. It loads secrets from `../vars/secrets.yml` and uses these key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Directory Structure

The playbook creates under `/opt/infra/`:

- `/opt/infra/caddy/` — Caddyfile and data directory
- `/opt/infra/pxe/` — TFTP root for netboot.xyz images

All owned by `maynard:maynard` with `0755` permissions.

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP/SSH |
| TFTP (PXE) | `69` | TFTP |
| DNS | `53` | UDP/TCP |

### Service Management

- **Pi-hole FTL** — Restarted via handler when dnsmasq drop-ins change.
- **Caddy** — Runs as a Docker container; config changes require container restart.
- **Autossh** — Managed as a systemd service under the `maynard` user.
- **Tailscale** — Installed via apt; configured separately for mesh VPN.

### Change Detection

The playbook uses `changed_when` guards on `pihole-FTL --config` commands to avoid false-positive change reports. The dnsmasq drop-in deployment uses `notify: Restart pihole-FTL` to ensure config changes take effect immediately.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows a machine to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used by PXE clients to download boot files. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current PCs. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs. |
| **MAC** | Media Access Control — a unique hardware address assigned to every network interface. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **VPN** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:16 PM EST.*
