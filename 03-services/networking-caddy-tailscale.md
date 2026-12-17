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

Each `.home` name also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` entry — all pointing to `192.168.1.2`.

### Caddy Reverse Proxy

Caddy runs as a Docker container. Its `Caddyfile` is deployed by the playbook to `/opt/infra/caddy/Caddyfile` and defines routing rules:

| Virtual Host | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The catch-all `:80` block proxies to `host.docker.internal:8080` (Pi-hole's own web interface). The `raphael.home` route is the only one gated by HTTP basic auth, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot logic:
- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Excludes Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) via `dhcp-mac=set:rpi`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe` on `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:
- `address=/raphael.home/192.168.1.2` — ensures the Raphael hostname resolves correctly at the dnsmasq level.

### Autossh Tunnel

The playbook configures an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on `ai-master.home`. This runs under the `maynard` user account and provides the backend that Caddy proxies `raphael.home` traffic to via `host.docker.internal:8090`.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and uses these key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories owned by `maynard`:

- `/opt/infra/` — root infrastructure directory
- `/opt/infra/caddy/` — Caddyfile and config
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/pxe/` — PXE boot images (netboot.xyz)

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole web UI | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin (family-apps) | `8096` | HTTP |
| Immich (family-apps) | `2283` | HTTP |
| Wiki (192.168.1.116) | `8080` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler, ensuring DNS configuration changes take effect immediately.

### Tailscale Integration

Tailscale is installed on the Pi-hole node to provide encrypted mesh networking across the homelab. This allows remote access to services without exposing ports on the local network. The autossh tunnel to ai-master operates over this Tailscale mesh, keeping Raphael traffic encrypted end-to-end.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:49 PM EST.*
