# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` host (`192.168.1.2`) is the homelab's network gateway node. It runs four tightly-coupled services: **Pi-hole** for DNS and DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account with `become: true`.

---

## 1. What Is Installed & Configured

The playbook installs these packages via `apt`:

| Package | Purpose |
|---|---|
| `autossh` | Persistent SSH tunnel daemon |
| `docker.io` | Container runtime |
| `docker-compose` | Multi-container orchestration |
| `tailscale` | WireGuard-based mesh VPN |

Pi-hole v6 is already present on the host. The playbook configures it through the `pihole-FTL --config` CLI and deploys custom `dnsmasq.d` drop-in files. Caddy runs as a Docker container with its config and data persisted under `/opt/infra/caddy/`.

---

## 2. What Each Service Does

### Pi-hole (DNS + DHCP)

Pi-hole acts as the network's DNS resolver and DHCP server. It forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`) and resolves local `.home` hostnames to `192.168.1.2` so that Caddy can intercept them.

**Local DNS entries** (configured via `pihole-FTL --config dns.hosts`):

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

All resolve to the Pi-hole box itself because Caddy sits in front and reverse-proxies to the actual backend.

### Caddy (Reverse Proxy)

Caddy runs in Docker and listens on `:80`. It routes traffic by hostname to the correct backend:

| Virtual Host | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.99:8080` |

The `raphael.home` route is protected with HTTP Basic Auth (credentials stored in `secrets.yml`). The `host.docker.internal` references point to services running directly on the Pi-hole host or reached via the autossh tunnel.

### autossh (SSH Tunnel)

A persistent SSH tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is how Caddy reaches the Raphael AI service despite it running on a different machine.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based encrypted mesh networking, allowing remote access to the homelab without exposing ports to the internet.

### PXE Boot (dnsmasq drop-in)

The playbook also deploys `02-pxe.conf` into `/etc/dnsmasq.d/`, enabling PXE/TFTP boot services. It serves `netboot.xyz` images to BIOS and EFI clients (excluding Raspberry Pi MACs), with TFTP root at `/opt/infra/pxe`.

---

## 3. How It's Wired Together

### Directory Layout

- `/opt/infra/caddy/` — Caddyfile, data, and config (owned by `maynard`)
- `/opt/infra/pxe/` — PXE boot images
- `/etc/dnsmasq.d/` — Pi-hole drop-in configs (`02-pxe.conf`, `05-raphael-dns.conf`)

### Data Flow

1. A client requests `jellyfin.home` → Pi-hole resolves to `192.168.1.2`
2. Caddy on `:80` matches the `Host` header and proxies to `192.168.1.10:8096`
3. For `raphael.home`, Caddy proxies to `localhost:8090`, which autossh tunnels to `192.168.1.102`
4. For `wiki.home`, Caddy proxies directly to `192.168.1.99:8080` (OtterWiki)

### Key Ports

- **80** — Caddy (HTTP reverse proxy entry point)
- **8090** — autossh tunnel → Raphael AI on ai-master
- **8080** — Pi-hole dashboard / pihole.home backend
- **8096** — Jellyfin on family-apps (`192.168.1.10`)
- **2283** — Immich on family-apps (`192.168.1.10`)
- **8080** — OtterWiki on wiki host (`192.168.1.99`)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:32 PM EST.*
