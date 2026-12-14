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

Pi-hole v6 is configured entirely via `pihole-FTL --config` commands in the Ansible playbook — no manual edits. Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |
| `kanban.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the single ingress point. Upstream DNS is set to Cloudflare resolvers (`1.1.1.1`, `1.0.0.1`) via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6 also requires explicit enablement of `/etc/dnsmasq.d` drop-in loading:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### Caddy Reverse Proxy

Caddy runs in Docker with its config deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). The routing table:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`). All other services are open on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7,9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded. Boot files served from `/opt/infra/pxe` via TFTP: `netboot.xyz.kpxe` for BIOS, `netboot.xyz.efi` for EFI.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override as a belt-and-suspenders DNS entry.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through Tailscale to the Raphael web runner on `ai-master.home`. This allows Caddy (on the Pi-hole host) to reach a service running on a completely different machine without exposing it to the LAN.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The entire stack is provisioned by a single Ansible playbook targeting `hosts: pihole` with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Directory structure created:**

| Path | Purpose |
|---|---|
| `/opt/infra/` | Root for all infra configs |
| `/opt/infra/caddy/` | Caddyfile location |
| `/opt/infra/caddy/data` | Caddy data volume |
| `/opt/infra/caddy/config` | Caddy config volume |
| `/opt/infra/pxe/` | PXE boot images |

All owned by `maynard:maynard`.

**Key variables** (from playbook vars and `secrets.yml`):

| Variable | Value / Source |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |
| `raphael_auth_user` | `secrets.yml` |
| `raphael_auth_hash` | `secrets.yml` |

**Task flow:**

1. Install packages (apt).
2. Enable Pi-hole v6 dnsmasq.d loading.
3. Set upstream DNS servers.
4. Set local DNS host records.
5. Deploy dnsmasq drop-in files → notify handler restarts `pihole-FTL`.
6. Create `/opt/infra` directory tree.
7. Deploy Caddyfile to `/opt/infra/caddy/Caddyfile`.
8. Configure autossh tunnel for port `8090`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Caddy (ingress) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin | `8096` | HTTP |
| Immich | `2283` | HTTP |
| Wiki | `8080` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Tailscale Integration

Tailscale is installed on the Pi-hole host and provides the encrypted mesh overlay. The autossh tunnel leverages Tailscale networking to reach `ai-master.home` securely. This means remote access to Raphael works from any Tailscale-joined device without port forwarding or exposing services to

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:01 AM EST.*
