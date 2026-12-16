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

Caddy runs as a Docker container. Its `Caddyfile` is deployed to `/opt/infra/caddy/Caddyfile` by the playbook and defines routing rules:

| Hostname | Proxies To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). All other routes are open on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from PXE boot. Non-RPi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override.

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account and is the reason `raphael.home` proxies through `host.docker.internal:8090` rather than directly to ai-master.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` with subdirectories for `caddy`, `caddy/data`, and `pxe`, all owned by the `tunnel_user`.

### Task Flow

1. **Install packages** — `apt` with cache refresh.
2. **Enable dnsmasq drop-in loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare IPs.
4. **Deploy dnsmasq drop-ins** — Copy `02-pxe.conf` and `05-raphael-dns.conf`; notify handler restarts `pihole-FTL`.
5. **Create directory structure** — `/opt/infra/`, `/opt/infra/caddy/`, `/opt/infra/caddy/data/`, `/opt/infra/pxe/`.
6. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile` with full routing config.
7. **Configure autossh tunnel** — Systemd service for `raphael-tunnel` on port `8090`.

### Port Summary

| Port | Service | Notes |
|---|---|---|
| `80` | Caddy reverse proxy | All HTTP traffic |
| `8080` | Pi-hole admin / default | `host.docker.internal` |
| `8090` | Raphael web runner | Via autossh tunnel |
| `8096` | Jellyfin | On `family-apps.home` |
| `2283` | Immich | On `family-apps.home` |
| `69` | TFTP | PXE boot files |

### Wiki Planner Integration

The `_wiki_planner.py` tool watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering wiki regeneration when any of these files are modified. This ensures the networking documentation stays in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:40 AM EST.*
