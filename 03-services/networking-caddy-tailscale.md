# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers five core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Upstream DNS is set to Cloudflare resolvers (`1.1.1.1`, `1.0.0.1`) via `pihole-FTL --config dns.upstreams`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). It defines host-based routing rules:

| Hostname | Proxies To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also routes to `host.docker.internal:8080`. Only `raphael.home` is protected with HTTP basic auth (credentials from `secrets.yml`).

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to ai-master, forwarding local port `8090` to the Raphael web runner. This allows Caddy on the Pi-hole node to reach a service running on a different machine without exposing that service to the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (client-arch `0`) and EFI x86_64 (client-arch `7`, `9`) clients. Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` directive.

Pi-hole v6 must have `misc.etc_dnsmasq_d` enabled (set via `pihole-FTL --config`) for these drop-ins to load.

## 3. Deployment & Wiring

### Ansible Playbook

The playbook `homelab-iac/playbooks/pihole.yml` targets the `pihole` host group with `become: true`. It loads secrets from `../vars/secrets.yml` and defines key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale` via apt.

### Directory Structure

Created under `/opt/infra/` (owned by `maynard`):

- `/opt/infra/caddy/` — Caddyfile and Docker data/config dirs
- `/opt/infra/pxe/` — TFTP root for netboot images

### Task Flow

1. Install packages (autossh, docker, tailscale)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS (Cloudflare)
4. Set local DNS host entries
5. Deploy dnsmasq drop-in files (PXE + Raphael DNS)
6. Create `/opt/infra` directory structure
7. Deploy Caddyfile to `/opt/infra/caddy/Caddyfile`

A handler restarts `pihole-FTL` when dnsmasq configs change.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy HTTP | `80` | TCP |
| Pi-hole web (FTL) | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — lightweight protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used for UEFI boot on x86_64 systems. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot. |
| **FTL** | Pi-hole's core DNS engine (FTL stands for "Faster than Light"). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **Tailscale** | A mesh VPN service that creates encrypted peer-to-peer

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:51 PM EST.*
