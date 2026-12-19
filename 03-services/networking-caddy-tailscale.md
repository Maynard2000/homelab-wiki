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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` and owned by the `maynard` tunnel user. It defines these routes:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also proxies to `host.docker.internal:8080`. The `raphael.home` route is the only one gated by `basic_auth`, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from PXE boot. Non-RPi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) via TFTP from `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry as a redundant DNS override.

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs as user `maynard` and is the bridge between Caddy's Docker container (via `host.docker.internal`) and the remote runner.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` and subdirectories exist with correct ownership:

- `/opt/infra` — owned by `maynard`
- `/opt/infra/caddy` — owned by `maynard`
- `/opt/infra/caddy/data` — owned by `maynard`

### Execution Order

1. Install packages (`apt`).
2. Enable Pi-hole v6 dnsmasq drop-in loading via `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. Set upstream DNS servers via `pihole-FTL --config dns.upstreams`.
4. Deploy dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`) — triggers `Restart pihole-FTL` handler.
5. Create `/opt/infra` directory structure.
6. Deploy Caddyfile to `/opt/infra/caddy/Caddyfile`.
7. Set up autossh tunnel for port `8090` to ai-master.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | SSH |
| Jellyfin (family-apps) | `8096` | HTTP |
| Immich (family-apps) | `2283` | HTTP |
| Wiki (192.168.1.116) | `8080` | HTTP |

### Profile Integration

The `profile_infra.yaml` file references the Pi-hole playbook through the wiki planner's watch list: any changes to files matching `pihole`, `caddy`, `tailscale`, or `profile_infra.yaml` trigger a wiki regeneration for this page.

## Learning Corner: Acronyms (TLAs)

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:34 AM EST.*
