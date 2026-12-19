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

Each hostname also has a `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev` for metrics.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by hostname:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is the only one gated by **basic auth** (`basic_auth` directive with credentials from `secrets.yml`). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac` tags. TFTP root is `/opt/infra/pxe`, serving `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI).
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry for the Raphael service.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs as user `maynard` and is managed via systemd.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Directory Structure

The playbook creates under `/opt/infra/`:

- `/opt/infra/caddy/` — Caddyfile and config data
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/pxe/` — PXE boot images

All owned by `maynard:maynard`, mode `0755`.

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| TFTP (PXE) | `69` | TFTP |
| DNS | `53` | UDP/TCP |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler to apply DNS configuration immediately.

### Tailscale

Tailscale is installed and provides the mesh VPN overlay. The autossh tunnel to ai-master operates over this encrypted path, ensuring Raphael runner access is secure even from outside the LAN.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — lightweight file transfer used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used by UEFI-booted machines. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for older PCs. |
| **MAC** | Media Access Control address — unique hardware identifier for a network interface. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication. |
| **FTL** | FTLDNS — Pi-hole's DNS engine (Faster Than

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:45 PM EST.*
