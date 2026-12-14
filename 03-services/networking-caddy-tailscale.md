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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the single ingress point. Upstream DNS is set to Cloudflare resolvers via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the `pihole.yml` playbook. It defines host-based routing:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). Caddy runs as a Docker container with persistent data and config volumes under `/opt/infra/caddy/data` and `/opt/infra/caddy/config`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection from the Pi-hole host to ai-master, forwarding local port `8090` to the Raphael web runner. The tunnel runs under the `maynard` user account. This allows Caddy — which only sees `host.docker.internal:8090` — to reach a service running on a completely different machine without exposing that machine directly to the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac=set:rpi` tags.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

Pi-hole v6 must have `misc.etc_dnsmasq_d` enabled (set via `pihole-FTL --config`) for these drop-ins to load.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures the following layout under `/opt/infra`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   ├── data/
│   └── config/
└── pxe/
```

All owned by `maynard:maynard` with `0755` permissions.

### Service Order

1. **Pi-hole FTL** is configured first (upstreams, hosts, dnsmasq.d toggle).
2. **dnsmasq drop-ins** are copied, triggering a `pihole-FTL` restart via handler.
3. **Caddy** is deployed and started via Docker Compose.
4. **Autossh tunnel** is established to ai-master on port `8090`.
5. **Tailscale** is available for mesh VPN access to the node.

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (HTTP) | `80` | TCP |
| Pi-hole FTL (DNS) | `53` | UDP/TCP |
| Autossh tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot eXecution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple, connectionless protocol used to deliver boot files. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI-booted systems. |
| **BIOS** | Basic Input/Output System

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:11 AM EST.*
