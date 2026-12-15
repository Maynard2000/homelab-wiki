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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` record.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the `pihole.yml` playbook. It defines six routing rules:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |
| `:80` (default) | `host.docker.internal:8080` | None |

The `raphael.home` route is the only one protected by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). Caddy runs inside Docker and reaches host-local services via `host.docker.internal`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from PXE boot. TFTP root is `/opt/infra/pxe`. Boot files are `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI), served from `192.168.1.2`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` dnsmasq directive as a redundant DNS entry.

### Autossh Tunnel

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account.

## 3. Deployment & Wiring

### Playbook: `pihole.yml`

The entire stack is provisioned by a single Ansible playbook targeting the `pihole` host group with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Directory structure created under `/opt/infra/`:**

| Path | Purpose |
|---|---|
| `/opt/infra/` | Root, owned by `maynard` |
| `/opt/infra/caddy/` | Caddyfile and config |
| `/opt/infra/caddy/data/` | Caddy persistent data |
| `/opt/infra/pxe/` | TFTP root for netboot.xyz |

**Key task sequence:**

1. Install system packages (apt).
2. Enable Pi-hole v6 dnsmasq drop-in loading via `pihole-FTL --config`.
3. Set upstream DNS to Cloudflare resolvers.
4. Deploy dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`); notify handler restarts `pihole-FTL`.
5. Create `/opt/infra` directory tree.
6. Deploy Caddyfile to `/opt/infra/caddy/Caddyfile`.
7. Configure autossh tunnel for Raphael web runner on port `8090`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin (family-apps) | `8096` | HTTP |
| Immich (family-apps) | `2283` | HTTP |
| Wiki (192.168.1.116) | `8080` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Secrets & Variables

Sensitive values are loaded from `../vars/secrets.yml`. Key variables used across the playbook:

- `tunnel_user` — `maynard` (file ownership, autossh user)
- `family_apps_ip` — `family-apps.home`
- `ai_master_ip` — `ai-master.home`
- `raphael_auth_user` / `raphael_auth_hash` — Caddy basic auth credentials

### Tailscale

Tailscale is installed as a package and provides the encrypted mesh overlay that allows the pihole node to reach `ai-master.home` for the autossh tunnel. It operates at the network layer beneath all other services, ensuring traffic between nodes is encrypted regardless of physical network topology.

---

## Learning Corner: Acronyms (TLAs) & Key

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:08 AM EST.*
