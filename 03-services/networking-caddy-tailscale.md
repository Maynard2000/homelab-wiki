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
| `kanban-dev.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy is the single ingress point. Upstream DNS is set to Cloudflare via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6 also requires explicit opt-in to load `/etc/dnsmasq.d` drop-ins:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the Ansible playbook and owned by the `maynard` user. It defines host-based routing:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). A catch-all `:80` block also proxies to `host.docker.internal:8080` for unmatched requests.

### PXE Boot (dnsmasq Drop-ins)

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7,9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac` tags. Boot files are served from TFTP root `/opt/infra/pxe`:
  - BIOS → `netboot.xyz.kpxe`
  - EFI → `netboot.xyz.efi`
- **`05-raphael-dns.conf`** — Adds a redundant DNS entry: `address=/raphael.home/192.168.1.2`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through Tailscale to the Raphael web runner on `ai-master.home`. The tunnel runs as the `maynard` user and is managed as a systemd service.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The entire stack is provisioned by a single playbook targeting the `pihole` host group with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Key variables:**

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

**Directory structure created:**

| Path | Owner | Purpose |
|---|---|---|
| `/opt/infra` | `maynard` | Root infra directory |
| `/opt/infra/caddy` | `maynard` | Caddyfile location |
| `/opt/infra/caddy/data` | `maynard` | Caddy persistent data |
| `/opt/infra/pxe` | root | TFTP boot images |

**Task flow:**

1. Install packages (apt).
2. Enable Pi-hole v6 dnsmasq.d loading.
3. Set upstream DNS to Cloudflare.
4. Deploy dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`).
5. Create `/opt/infra` directory tree.
6. Deploy Caddyfile to `/opt/infra/caddy/Caddyfile`.
7. Configure autossh tunnel for port `8090`.
8. Install Tailscale and join the mesh network.

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `80` | Caddy reverse proxy | HTTP |
| `69` | TFTP (PXE boot) | UDP |
| `8080` | Pi-hole web UI | HTTP |
| `8090` | Raphael tunnel | HTTP |

### Wiki Planner Integration

The wiki planner (`_wiki_planner.py`) watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering a periodic review of this page. The planner matches keywords (`pihole`, `caddy`, `autossh`, `tailscale`, `serve`, `reverse proxy`, `raphael.home`, `wiki.home`) to ensure documentation stays in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:11 PM EST.*
