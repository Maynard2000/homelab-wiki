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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the single ingress point. A dnsmasq drop-in (`05-raphael-dns.conf`) adds an explicit `address=/raphael.home/192.168.1.2` entry as a belt-and-suspenders measure.

Upstream DNS is set to Cloudflare resolvers via:

```
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6's legacy `/etc/dnsmasq.d` loading is explicitly enabled with `misc.etc_dnsmasq_d true`, allowing custom drop-in files to coexist with Pi-hole's own configuration.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. Each `.home` hostname maps to a backend:

| Hostname | Backend Target | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials defined in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080` as a default.

### Autossh Tunnels

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on `ai-master.home`. This tunnel runs under the `maynard` user account and keeps a persistent SSH connection open, allowing Caddy to reach the runner via `host.docker.internal:8090` without exposing the port on the LAN.

### PXE Boot Service

A dnsmasq drop-in (`02-pxe.conf`) configures TFTP-based network booting:

- **BIOS clients** (arch 0) receive `netboot.xyz.kpxe`.
- **EFI x86_64 clients** (arch 7, 9) receive `netboot.xyz.efi`.
- **Raspberry Pi MACs** (prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac=set:rpi` tags.

TFTP root is `/opt/infra/pxe`, owned by the `maynard` user.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is deployed via `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates the following layout under `/opt/infra`:

| Path | Purpose |
|---|---|
| `/opt/infra` | Root directory |
| `/opt/infra/caddy` | Caddyfile location |
| `/opt/infra/caddy/data` | Caddy data volume |
| `/opt/infra/caddy/config` | Caddy config volume |
| `/opt/infra/pxe` | TFTP boot images |

All directories are owned by `maynard:maynard` with `0755` permissions. The Caddyfile itself is deployed with `0644` permissions.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (ingress) | `80` | HTTP |
| Pi-hole FTL | `8080` | HTTP/API |
| Raphael tunnel | `8090` | SSH → HTTP |
| Jellyfin | `8096` | HTTP |
| Immich | `2283` | HTTP |
| Wiki | `8080` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Secrets

Sensitive values — `raphael_auth_user`, `raphael_auth_hash` — are loaded from `../vars/secrets.yml` and never hardcoded in the playbook.

### Drift Detection

The `_wiki_planner.py` tool watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering wiki regeneration when any of these files are modified.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates hostnames (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows machines to boot from the network instead of local storage

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:03 AM EST.*
