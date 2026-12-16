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
| `kanban-dev.home` | `192.168.1.2` |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` record.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by hostname:

| Virtual Host | Proxies To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`). All other services are open on the LAN.

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH forward from the Pi-hole host to ai-master, mapping local port `8090` to the Raphael web runner. The tunnel runs under the `maynard` user account. Caddy's `host.docker.internal:8090` reference reaches this forwarded port from inside the Caddy container.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients, and serves `netboot.xyz.kpxe` or `netboot.xyz.efi` respectively. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from PXE boot.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override for the Raphael service.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra/` exists with subdirectories for Caddy config and data, owned by `maynard:maynard` at mode `0755`.

### Service Restart

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler, ensuring DNS configuration takes effect immediately.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin (via Caddy) | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin (family-apps) | `8096` | HTTP |
| Immich (family-apps) | `2283` | HTTP |
| Wiki (192.168.1.116) | `8080` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Tailscale

Tailscale is installed on the Pi-hole host to provide encrypted mesh VPN access. This allows remote devices to reach the homelab services without exposing ports to the internet. The autossh tunnel to ai-master operates over this Tailscale mesh or the local LAN.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot eXecution Environment — boots a machine over the network using TFTP/DHCP, before an OS is installed. |
| **TFTP** | Trivial File Transfer Protocol — a simple, connectionless protocol used by PXE to download boot files. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used for UEFI boot on x86_64 systems. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot; `client-arch 0

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:46 PM EST.*
