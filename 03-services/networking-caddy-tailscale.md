# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers three core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare.
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master.

The architecture is layered. Pi-hole sits at the DNS layer, mapping every `.home` service to `192.168.1.2`. Caddy then inspects the `Host` header and proxies to the real backend — which may be on the same host, on `family_apps` (`192.168.1.10`), or through an SSH tunnel to ai-master (`192.168.1.102`).

A request to `http://raphael.home` flows:

> Client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

Pi-hole also handles **DHCP and PXE boot** via dnsmasq drop-ins, serving netboot.xyz images for BIOS and EFI clients while excluding Raspberry Pi MACs.

---

## 2. Configuration & Components

### DNS & Hosts

Pi-hole v6 is configured entirely via `pihole-FTL --config` commands in the Ansible playbook — no manual edits. Upstream DNS is set to Cloudflare resolvers (`1.1.1.1`, `1.0.0.1`). Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy handles the actual routing. A separate dnsmasq drop-in (`05-raphael-dns.conf`) adds an explicit `address=/raphael.home/192.168.1.2` entry for redundancy.

### Caddy Reverse Proxy

Caddy runs in Docker on the Pi-hole host. Its `Caddyfile` is deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). Routing rules:

| Domain | Backend | Notes |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | Pi-hole admin |
| `jellyfin.home` | `192.168.1.10:8096` | Media server |
| `immich.home` | `192.168.1.10:2283` | Photo library |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | Wiki service |

The `:80` catch-all block also proxies to `host.docker.internal:8080`. The `raphael.home` route is protected by **basic auth** (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`).

### dnsmasq Drop-ins

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP (`/opt/infra/pxe`), matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`), and serves `netboot.xyz.kpxe` / `netboot.xyz.efi`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac=set:rpi`.
- **`05-raphael-dns.conf`** — Explicit DNS override for `raphael.home`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master (`192.168.1.102`). This is managed as a systemd service under user `maynard`.

---

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `piole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale` via apt.

### Directory Structure

The playbook creates under `/opt/infra/`:

- `caddy/` — Caddyfile, `data/`, and `config/` subdirectories
- `pxe/` — TFTP root for PXE boot images

All owned by `maynard:maynard`, mode `0755`.

### Pi-hole v6 Configuration Steps

1. Enable dnsmasq.d loading: `pihole-FTL --config misc.etc_dnsmasq_d true`
2. Set upstreams: `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`
3. Set local hosts: `pihole-FTL --config dns.hosts '[...]'`
4. Deploy dnsmasq drop-ins → triggers `Restart pihole-FTL` handler

### Secrets

Sensitive values (`raphael_auth_user`, `raphael_auth_hash`) are loaded from `../vars/secrets.yml` and never hardcoded in the playbook.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining the network. |
| **PXE** | Preboot eXecution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used by PXE to download boot files. |
| **FTL** | FTl (Faster Than Light) — Pi-hole v6's DNS engine, a rewrite of dnsmasq in C. |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole v6 can load custom drop-in configs from `/etc/dnsmasq.d/`. |
| **Caddy** | A web server that acts as a reverse proxy, routing requests to different backends by hostname. |
| **Reverse Proxy** | A server that sits in front of backend services, forwarding client requests to the right one. |
| **Tailscale** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:52 PM EST.*
