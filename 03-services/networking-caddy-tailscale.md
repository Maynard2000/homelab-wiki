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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`. All resolve to `192.168.1.2` where Caddy handles the actual routing.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. The routing table:

| Hostname | Backend Target | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The default `:80` block also proxies to `host.docker.internal:8080` as a catch-all. The `raphael.home` route is the only one gated by HTTP basic auth, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients. Excludes Raspberry Pi MAC addresses (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2` at the dnsmasq level for redundancy.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account and is managed as a systemd service.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale` via apt.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets are loaded from `../vars/secrets.yml`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Directory Structure

The playbook creates under `/opt/infra/`:

- `/opt/infra/caddy/` — Caddyfile and data directories
- `/opt/infra/pxe/` — TFTP root for netboot.xyz images

All owned by `maynard:maynard` with mode `0755`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | TCP/UDP |
| Caddy HTTP | `80` | TCP |
| Pi-hole web (FTL) | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

### Service Dependencies

Pi-hole-FTL must be restarted after dnsmasq drop-in changes (handled via Ansible `notify: Restart pihole-FTL`). Caddy depends on Docker being available. The autossh tunnel requires SSH key access to `ai-master.home`.

### Tailscale Integration

Tailscale is installed on the Pi-hole node to provide mesh VPN access. This allows remote devices to reach `.home` services without being on the local LAN. The exact tailnet ACL configuration is managed outside this playbook.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — lightweight protocol used by PXE clients to download boot images. |
| **FTL** | Pi-hole's Fast Telemetry Layer — the core DNS engine that replaces dnsmasq in Pi-hole v6. |
| **Caddy** | A web server that acts as a reverse proxy, routing requests to backends based on

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:44 AM EST.*
