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

Each `.home` name also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` and owned by the `maynard` tunnel user. It defines host-based routing:

| Hostname | Proxies To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `:80` catch-all block also proxies to `host.docker.internal:8080`. The `raphael.home` route is gated by HTTP basic auth using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac=set:rpi`. Non-RPi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) from the TFTP root at `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2` at the dnsmasq level.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. This tunnel runs as the `maynard` user and is managed via systemd.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook Execution

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | TCP/UDP |
| Caddy HTTP | `80` | TCP |
| Pi-hole admin | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

### Directory Structure

The playbook creates under `/opt/infra/`:

- `/opt/infra/caddy/` — Caddyfile and data directory
- `/opt/infra/pxe/` — TFTP root for netboot.xyz images

All owned by `maynard:maynard` with `0755` permissions.

### dnsmasq Drop-in Notifications

Changes to any dnsmasq drop-in file trigger a handler that restarts `pihole-FTL`, ensuring DNS configuration takes effect immediately.

### Tailscale Integration

Tailscale is installed on the Pi-hole node to provide mesh VPN access. The autossh tunnel leverages this encrypted path to reach `ai-master.home` for the Raphael runner, keeping traffic off the public internet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — lightweight protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used for UEFI boot on x86-64 systems. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot. |
| **MAC** | Media Access Control — unique hardware address assigned to a network interface. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **VPN** | Virtual Private Network — encrypted tunnel between devices over an untrusted network. |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like DNS, PXE, or TFTP. |
| **Reverse Proxy** | A server that sits in front of backends, routing incoming requests to the correct service based on the hostname or path. |
| **Basic Auth** | HTTP

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:19 PM EST.*
