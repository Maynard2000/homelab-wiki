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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Upstream DNS is set to Cloudflare resolvers via `pihole-FTL --config dns.upstreams`.

### Caddy Reverse Proxy

The Caddyfile is deployed by the playbook to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). It defines six routing rules:

| Hostname | Backend | Notes |
|---|---|---|
| `:80` (default) | `host.docker.internal:8080` | Catch-all |
| `pihole.home` | `host.docker.internal:8080` | Pi-hole admin |
| `jellyfin.home` | `192.168.1.10:8096` | Media server |
| `immich.home` | `192.168.1.10:2283` | Photo library |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | Wiki service |

The `raphael.home` route is the only one protected by **basic auth**, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on ai-master (`192.168.1.102`). This allows Caddy — running in Docker on the Pi-hole host — to reach the runner via `host.docker.internal:8090` without exposing the runner directly on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`), and serves `netboot.xyz.kpxe` / `netboot.xyz.efi`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac=set:rpi`.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`.

---

## 3. Deployment & Wiring

### Packages & Services

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`. Caddy runs as a Docker container with persistent data and config directories under `/opt/infra/caddy/`.

### Directory Structure

| Path | Purpose |
|---|---|
| `/opt/infra/` | Root infra directory |
| `/opt/infra/caddy/` | Caddyfile + Docker dirs |
| `/opt/infra/caddy/data` | Caddy TLS/data persistence |
| `/opt/infra/caddy/config` | Caddy config persistence |
| `/opt/infra/pxe` | TFTP root for netboot.xyz |

All directories are owned by user `maynard` with mode `0755`.

### Playbook Execution

The playbook `pihole.yml` targets the `pihole` host group with `become: true`. It loads secrets from `../vars/secrets.yml` and defines key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

Tasks run in order: install packages → configure Pi-hole FTL (upstreams, hosts, dnsmasq.d loading) → deploy dnsmasq drop-ins → create directory structure → deploy Caddyfile. Drop-in changes trigger a `Restart pihole-FTL` handler.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Caddy (HTTP) | `80` | TCP |
| Pi-hole admin | `8080` | TCP |
| Raphael tunnel | `8090` | TCP/SSH |
| Jellyfin | `8096` | TCP |
| Immich | `2283` | TCP |
| TFTP (PXE) | `69` | UDP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple, low-overhead file transfer used by PXE to download

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:47 AM EST.*
