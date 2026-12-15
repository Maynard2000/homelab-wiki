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

All resolve to `192.168.1.2` because Caddy is the single ingress point. Each `.home` name also has a corresponding `.maynard-homelab.dev` entry for external access via Tailscale.

Upstream DNS is set to Cloudflare resolvers via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the playbook, owned by the `maynard` user. It defines host-based routing:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also proxies to `host.docker.internal:8080`. The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients. Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. This allows Caddy (running on pihole) to reach the runner via `host.docker.internal:8090` without exposing the runner directly on the LAN.

## 3. Deployment & Wiring

### Packages & Prerequisites

The playbook installs four packages on the Pi-hole host:

- `autossh` — persistent SSH tunnel
- `docker.io` + `docker-compose` — Caddy container runtime
- `tailscale` — mesh VPN

### Directory Structure

The playbook creates under `/opt/infra/`, all owned by `maynard`:

| Path | Purpose |
|---|---|
| `/opt/infra/` | Root infra directory |
| `/opt/infra/caddy/` | Caddyfile location |
| `/opt/infra/caddy/data/` | Caddy data volume |
| `/opt/infra/pxe/` | TFTP root for netboot images |

### Playbook Execution

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets (auth hashes, tunnel keys) are loaded from `../vars/secrets.yml`. The playbook is watched by the wiki planner for changes to files matching `pihole`, `caddy`, `tailscale`, or `profile_infra.yaml`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (HTTP) | `80` | TCP |
| Pi-hole web | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| Jellyfin | `8096` | TCP |
| Immich | `2283` | TCP |
| TFTP (PXE) | `69` | UDP |

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot eXecution Environment — boots a machine over the network using TFTP, before an OS is installed. |
| **TFTP** | Trivial File Transfer Protocol — a simple, connectionless protocol used mainly for booting machines (PXE). |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used for booting on UEFI systems. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:48 PM EST.*
