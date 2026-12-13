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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Upstream DNS is set to Cloudflare via `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.

### Caddy Reverse Proxy

The Caddyfile is deployed by Ansible to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). It defines six routing rules:

| Hostname | Backend Target | Auth |
|---|---|---|
| `:80` (default) | `host.docker.internal:8080` | None |
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `192.168.1.10:8096` | None |
| `immich.home` | `192.168.1.10:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

Caddy runs in Docker with persistent data and config directories at `/opt/infra/caddy/data` and `/opt/infra/caddy/config`. The `host.docker.internal` references allow Caddy to reach services running directly on the Pi-hole host (Pi-hole's own web UI on `:8080` and the autossh tunnel on `:8090`).

The `raphael.home` route is the only one protected by **basic auth**, using credentials (`raphael_auth_user` / `raphael_auth_hash`) stored in `secrets.yml`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on ai-master (`192.168.1.102`). This means Caddy never needs direct network access to ai-master — the tunnel handles connectivity, and Caddy just proxies to `localhost:8090` via `host.docker.internal`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from `192.168.1.2`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `tag:!rpi`.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`.

---

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Ansible creates the following layout under `/opt/infra/`, all owned by `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   ├── data/
│   └── config/
└── pxe/
```

### Task Flow

1. **Install packages** — `apt` with cache refresh.
2. **Enable dnsmasq.d** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config`.
4. **Set local DNS hosts** — All `.home` entries via `pihole-FTL --config`.
5. **Deploy dnsmasq drop-ins** — Copy `02-pxe.conf` and `05-raphael-dns.conf`; notify handler restarts `pihole-FTL`.
6. **Create directory structure** — `/opt/infra/` tree with correct ownership.
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile`.

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole web UI | `8080` | HTTP |
| Autossh → Raphael | `8090` | HTTP |
| Jellyfin (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:08 AM EST.*
