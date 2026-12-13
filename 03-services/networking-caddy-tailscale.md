# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers three core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`192.168.1.102`).

The architecture is layered. Pi-hole sits at the DNS layer, mapping every `.home` service to `192.168.1.2`. Caddy then inspects the `Host` header and proxies to the real backend — which may be on the same host, on `family_apps` (`192.168.1.10`), or through an SSH tunnel to ai-master.

A request to `http://raphael.home` flows:

> Client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

Pi-hole also handles **DHCP and PXE boot** via dnsmasq drop-ins, serving netboot.xyz images for BIOS and EFI clients while excluding Raspberry Pi MACs from PXE boot.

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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Clients never need to know the real backend IP.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (owned by `maynard`) and defines routing rules:

| Domain | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `192.168.1.10:8096` | None |
| `immich.home` | `192.168.1.10:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block proxies to `host.docker.internal:8080` as a default. Only `raphael.home` requires authentication, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (arch 0) and EFI x86-64 (arch 7, 9) clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi`. Raspberry Pi MACs (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are explicitly excluded via `tag:!rpi`.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master (`192.168.1.102`). The tunnel runs as user `maynard` and is the sole path between Caddy and the Raphael service.

---

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The entire stack is provisioned by a single playbook targeting `hosts: pihole` with `become: true`. Key tasks in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config dns.upstreams`.
4. **Set local DNS hosts** — All `.home` entries via `pihole-FTL --config dns.hosts`.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf`; notifies handler to restart `pihole-FTL`.
6. **Create directory structure** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` owned by `maynard`.
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile`.
8. **Download Alpine Linux** — Base image for netboot.xyz PXE boot support.

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Autossh tunnel (Raphael) | `8090` | SSH |
| Jellyfin (family_apps) | `8096` | HTTP |
| Immich (family_apps) | `2283` | HTTP |
| Wiki (192.168.1.116) | `8080` | HTTP |

### Secrets & Variables

Sensitive values (`raphael_auth_user`, `raphael_auth_hash`) are loaded from `../vars/secrets.yml`. Infrastructure IPs are defined as playbook vars: `pihole_ip`, `family_apps_ip`, `ai_master_ip`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **PXE** | Preboot eXecution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware that starts a computer. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting hardware. |
| **MAC** | Media Access Control address — a unique hardware identifier burned into a network interface. |
| **TLD

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:34 PM EST.*
