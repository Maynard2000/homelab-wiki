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

Each hostname also has a corresponding `.maynard-homelab.dev` entry (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`. All resolve to `192.168.1.2`.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. The routing table:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The Caddyfile is deployed by the playbook to `/opt/infra/caddy/Caddyfile` owned by the `maynard` user.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot logic:
- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) via `dhcp-mac` rules.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe`.
- Enables TFTP with prompt "Raspberry Pi Boot".

**`05-raphael-dns.conf`** — Explicit DNS override:
- `address=/raphael.home/192.168.1.2` — ensures `raphael.home` resolves locally even if upstream DNS caches interfere.

### Autossh Tunnel

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on `ai-master.home`. This tunnel runs as the `maynard` user and is managed as a systemd service.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The entire stack is provisioned by a single Ansible playbook targeting the `pihole` host group with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Key variables:**

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

**Task sequence:**

1. **Install packages** — apt installs autossh, Docker, docker-compose, tailscale.
2. **Enable dnsmasq drop-ins** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`.
6. **Deploy Caddyfile** — writes the reverse proxy config to `/opt/infra/caddy/Caddyfile`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin (family-apps) | `8096` | HTTP |
| Immich (family-apps) | `2283` | HTTP |
| Wiki | `8080` | HTTP |
| TFTP (PXE) | `69` | TFTP |
| DNS | `53` | UDP/TCP |

### Tailscale Integration

Tailscale is installed on the Pi-hole node and provides the encrypted mesh overlay. The autossh tunnel to `ai-master.home` relies on Tailscale routing for connectivity across the mesh, ensuring the Raphael runner is reachable even when the

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:07 PM EST.*
