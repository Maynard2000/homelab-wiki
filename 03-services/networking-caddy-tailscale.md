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

Each `.home` entry also has a `.maynard-homelab.dev` counterpart (e.g., `pihole.maynard-homelab.dev`), providing a secondary domain for external or split-horizon use.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by hostname:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is the only one protected by **basic auth** (`basic_auth` directive with a hashed credential pair). All other routes are open on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged and excluded. Non-RPi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) via TFTP from `/opt/infra/pxe` on `192.168.1.2`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry as a belt-and-suspenders DNS override.

### Autossh Tunnel

A systemd-managed **autossh** tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account.

### Installed Packages

The playbook installs four packages on the Pi-hole host: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook

The entire stack is provisioned by a single Ansible playbook: `pihole.yml`, targeting the `pihole` host group with `become: true`. It loads secrets from `../vars/secrets.yml` (containing `raphael_auth_user` and `raphael_auth_hash`).

### Key Paths

| Path | Purpose |
|---|---|
| `/etc/dnsmasq.d/02-pxe.conf` | PXE boot configuration |
| `/etc/dnsmasq.d/05-raphael-dns.conf` | Raphael DNS override |
| `/opt/infra/caddy/Caddyfile` | Caddy reverse proxy config |
| `/opt/infra/caddy/data` | Caddy persistent data |
| `/opt/infra/pxe` | TFTP root for PXE images |

### Port Summary

| Port | Service | Notes |
|---|---|---|
| `80` | Caddy (Docker) | All HTTP traffic |
| `8080` | Pi-hole admin | Via `host.docker.internal` |
| `8090` | Raphael runner | Autossh tunnel to ai-master |
| `8096` | Jellyfin | On `family-apps.home` |
| `2283` | Immich | On `family-apps.home` |
| `67/69` | DHCP/TFTP | dnsmasq PXE service |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler to apply DNS changes immediately.

### Directory Structure

The playbook ensures `/opt/infra`, `/opt/infra/caddy`, and `/opt/infra/caddy/data` exist with ownership set to `maynard:maynard` and mode `0755`. The `Caddyfile` itself is deployed with mode `0644`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current PCs. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs.

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:46 AM EST.*
