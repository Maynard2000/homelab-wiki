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

Caddy runs in Docker and listens on `:80`. It routes traffic by hostname:

| Virtual Host | Proxied To | Notes |
|---|---|---|
| `:80` (default) | `host.docker.internal:8080` | Pi-hole admin dashboard |
| `pihole.home` | `host.docker.internal:8080` | Pi-hole admin dashboard |
| `jellyfin.home` | `192.168.1.10:8096` | Jellyfin media server |
| `immich.home` | `192.168.1.10:2283` | Immich photo service |
| `raphael.home` | `host.docker.internal:8090` | Raphael web runner (via autossh tunnel) |
| `wiki.home` | `192.168.1.116:8080` | Wiki service on orin-nano |
| `:8081` | `/srv/pxe` (file server) | PXE boot file browser |

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (mode `0644`, owned by `maynard`). Caddy's data and config directories live at `/opt/infra/caddy/data` and `/opt/infra/caddy/config`, both owned by `maynard`.

### autossh (Persistent SSH Tunnels)

The playbook defines an autossh tunnel configuration:

| Tunnel Name | Description | Local Port |
|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` |

This forwards port `8090` on the Pi-hole box to the Raphael web runner running on `ai-master` (`192.168.1.102`). Caddy then proxies `raphael.home` to `host.docker.internal:8090`, which reaches the tunnel. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale is installed as a package and provides WireGuard-based mesh VPN access to the homelab from anywhere. It is managed independently of the other services but co-resides on the same host.

### PXE Boot Support (dnsmasq Drop-in)

The playbook deploys a `02-pxe.conf` dnsmasq drop-in that enables PXE booting:

- **BIOS clients** (arch 0) and **EFI x86_64 clients** (arch 7, 9) are matched via `dhcp-match`.
- **Raspberry Pi MAC prefixes** (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged as `rpi` and excluded from netboot.xyz.
- TFTP is enabled with root at `/opt/infra/pxe`.
- Non-Pi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) as their boot image.

A second drop-in `05-raphael-dns.conf` adds an explicit `address=/raphael.home/192.168.1.2` entry.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Flow

The playbook `pihole.yml` targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Tasks execute in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` with all five `.home` entries.
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler `Restart pihole-FTL`.
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe`, all owned by `maynard`.
7. **Deploy Caddyfile** — written to `/opt/infra/caddy/Caddyfile`, notifies handler `Reload Caddy`.

### Data Flow Diagram

```
Client Device
    │
    ▼ (DNS query for jellyfin.home)
Pi-hole (192.168.1.2:53)
    │  resolves to 192.168.1.2
    ▼
Caddy (192.168.1.2:80, Docker)
    │  routes by Host header
    ├─► jellyfin.home  → 192.168.1.10:8096
    ├─► immich.home    → 192.168.1.10:2283
    ├─► wiki.home      → 192.168.1.116:8080
    ├─► raphael.home   → host.docker.internal:8090
    │                         │
    │                         ▼ (autossh tunnel)
    │                    ai-master (192.168.1.102)
    └─► pihole.home    → host.docker.internal:8080
```

### Key Ports Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `67` | DHCP server | UDP |
| `69` | TFTP (PXE) | UDP |
| `80` | Caddy HTTP reverse proxy | TCP |
| `8081` | Caddy PXE file browser | TCP |
| `8090` | autossh tunnel → Raphael web runner | TCP |

### Handlers

- **Restart pihole-FTL** — triggered when dnsmasq drop-in files change.
- **Reload Caddy** — triggered when the Caddyfile changes, applying new routing rules without downtime.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:18 AM EST.*
