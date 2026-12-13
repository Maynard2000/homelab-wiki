# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers four core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`192.168.1.102`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.

The architecture is layered. Pi-hole sits at the DNS layer, mapping every `.home` service to `192.168.1.2`. Caddy then inspects the `Host` header and proxies to the real backend — which may be on the same host, on `family_apps` (`192.168.1.10`), or through an SSH tunnel to ai-master.

A request to `http://raphael.home` flows:

> Client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

---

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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Upstream DNS is set to Cloudflare via:

```
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled with `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom drop-in files.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (owned by `maynard`). It defines host-based routing:

| Hostname | Proxy Target | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family_apps:8096` | None |
| `immich.home` | `family_apps:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

A catch-all `:80` block also proxies to `host.docker.internal:8080` for unmatched requests. The `raphael.home` route is the only one gated by `basic_auth`, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master (`192.168.1.102`). This lets Caddy reach the runner via `host.docker.internal:8090` without exposing it on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac=set:rpi`. Boot files (`netboot.xyz.kpxe`, `netboot.xyz.efi`) are served from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry.

### Directory Structure

The playbook creates under `/opt/infra/`:

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/` | Caddyfile and Docker data |
| `/opt/infra/caddy/data/` | Caddy persistent data |
| `/opt/infra/caddy/config/` | Caddy config volume |
| `/opt/infra/pxe/` | TFTP root for netboot images |

All owned by `maynard:maynard`.

---

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

Secrets (basic auth credentials) are loaded from `../vars/secrets.yml`.

### Package Installation

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale` via `apt`.

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy HTTP | `80` | TCP |
| Pi-hole Dashboard | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

### Service Dependencies

Pi-hole-FTL restarts automatically when dnsmasq drop-in files change (via `notify: Restart pihole-FTL`). Caddy runs in Docker and reads its Caddyfile from the mounted volume. The autossh tunnel must be active before Caddy can proxy to `raphael.home`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple, connectionless protocol used to deliver boot files. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used for UEFI boot. |
| **MAC** | Media Access Control — a unique hardware address burned into a network interface. |
| **SSH** | Secure Shell — encrypted

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:54 PM EST.*
