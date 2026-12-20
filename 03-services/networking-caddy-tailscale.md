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

Each `.home` entry also has a `.maynard-homelab.dev` counterpart (e.g., `pihole.maynard-homelab.dev`), all pointing to the same IP.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`, deployed by the playbook. It listens on port `80` and routes by hostname:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is the only one protected by **basic auth**, using credentials defined in `secrets.yml`. The default `:80` block also proxies to `host.docker.internal:8080` as a catch-all.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches client architecture (BIOS arch `0`, EFI x86_64 arch `7`/`9`) and serves `netboot.xyz.kpxe` or `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `tag:!rpi`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry for the Raphael runner.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master. The tunnel runs under the `maynard` user account and is managed as a systemd service.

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

The playbook creates `/opt/infra/` owned by `maynard`, with subdirectories:

- `/opt/infra/caddy/` — Caddyfile and config
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/pxe/` — PXE boot images

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP/SSH |
| TFTP (PXE) | `69` | TFTP |
| DNS | `53` | UDP/TCP |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler, ensuring DNS configuration changes take effect immediately after playbook runs.

### Wiki Planner Integration

The wiki planner (`_wiki_planner.py`) watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering regeneration of this page when any of those sources change.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used here to serve PXE boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used for booting on UEFI systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and tunneling. |
| **TLS** | Transport Layer Security — the protocol that encrypts HTTPS traffic (Caddy handles this automatically). |
| **HTTP** | HyperText

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:49 PM EST.*
