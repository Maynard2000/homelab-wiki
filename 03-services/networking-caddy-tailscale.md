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

Each hostname also has a `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), providing a secondary domain for external or split-horizon access.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. It listens on `:80` and routes by `Host` header:

| Hostname | Proxied To | Notes |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | Pi-hole admin UI |
| `jellyfin.home` | `family-apps.home:8096` | Media server |
| `immich.home` | `family-apps.home:2283` | Photo manager |
| `raphael.home` | `host.docker.internal:8090` | Basic auth gated |
| `wiki.home` | `192.168.1.116:8080` | Wiki service |

The `raphael.home` route is protected by HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`). The default `:80` block also proxies to `host.docker.internal:8080` as a catch-all.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot logic:
- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Excludes Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) via `dhcp-mac=set:rpi`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe`.
- Enables TFTP and logs DHCP requests.

**`05-raphael-dns.conf`** — Explicit DNS override:
- `address=/raphael.home/192.168.1.2` — ensures `raphael.home` resolves to the Pi-hole node regardless of upstream DNS state.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. This tunnel runs under the `maynard` user account and is managed as a systemd service.

### Package Dependencies

The playbook installs four packages on the Pi-hole node:

| Package | Purpose |
|---|---|
| `autossh` | Persistent SSH tunnel management |
| `docker.io` | Container runtime for Caddy |
| `docker-compose` | Caddy container orchestration |
| `tailscale` | Encrypted mesh VPN |

## 3. Deployment & Wiring

### Playbook Execution

The entire stack is provisioned by a single Ansible playbook:

```
ansible-playbook playbooks/pihole.yml
```

- **Target host:** `pihole` (from inventory)
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets file:** `../vars/secrets.yml` (contains `raphael_auth_user`, `raphael_auth_hash`, and other credentials)

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Directory Structure

The playbook creates `/opt/infra/` owned by `maynard:maynard` with subdirectories:

- `/opt/infra/caddy/` — Caddyfile and configuration
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/pxe/` — PXE boot images (netboot.xyz)

### Ports Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `80` | Caddy reverse proxy | HTTP |
| `69` | TFTP (PXE boot) | UDP |
| `8090` | Raphael tunnel (autossh) | SSH forward |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler, ensuring DNS configuration changes take effect immediately without manual intervention.

### Wiki Planner Integration

The wiki planner (`_wiki_planner.py`) watches `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml` for changes, triggering regeneration of this page when any of these files are modified. The planner indexes files matching keywords: `pihole`, `caddy`, `autossh`, `tailscale`, `serve`, `reverse`, `proxy`, `raphael.home`, `wiki.home`.

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:49 AM EST.*
