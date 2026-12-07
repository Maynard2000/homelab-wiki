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

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (mode `0644`, owned by `maynard`). Caddy's data and config directories live at `/opt/infra/caddy/data` and `/opt/infra/caddy/config`.

### autossh (Persistent SSH Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole box to remote AI nodes. The playbook defines one tunnel:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai_master_ip` (`192.168.1.102`) |

This tunnel exposes the Raphael web runner (running on `ai-master`) at `localhost:8090` on the Pi-hole box. Caddy then proxies `raphael.home` to `host.docker.internal:8090`, making the service reachable over the LAN. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh VPN access to the homelab. It allows remote access to services without exposing them to the internet.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Structure

The entire setup is driven by `homelab-iac/playbooks/pihole.yml` targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

**Key variables:**

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Task Flow

1. **Install packages** — `apt` installs `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true` allows custom drop-in configs.
3. **Configure upstream DNS** — `pihole-FTL --config dns.upstreams` sets Cloudflare resolvers.
4. **Configure local DNS hosts** — `pihole-FTL --config dns.hosts` maps all `.home` hostnames to `192.168.1.2`.
5. **Deploy dnsmasq drop-ins** — Two files are written to `/etc/dnsmasq.d/`:
   - `02-pxe.conf` — PXE boot configuration (DHCP matching for BIOS/EFI clients, Raspberry Pi MAC detection, TFTP root at `/opt/infra/pxe`, netboot.xyz boot files).
   - `05-raphael-dns.conf` — Explicit DNS override: `address=/raphael.home/192.168.1.2`.
6. **Create directory structure** — `/opt/infra/`, `/opt/infra/caddy/`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` — all owned by `maynard`.
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile` with a handler to reload Caddy on change.

### Data Flow Diagram

```
Client Device
    │
    ▼ (DNS query for *.home)
Pi-hole (192.168.1.2:53)
    │  resolves all .home → 192.168.1.2
    ▼
Caddy (192.168.1.2:80)
    │  routes by Host header
    ├── pihole.home ──► host.docker.internal:8080 (Pi-hole admin)
    ├── jellyfin.home ──► 192.168.1.10:8096
    ├── immich.home ──► 192.168.1.10:2283
    ├── raphael.home ──► host.docker.internal:8090
    │                         │
    │                         ▼ (autossh tunnel)
    │                    ai-master (192.168.1.102)
    ├── wiki.home ──► 192.168.1.116:8080 (orin-nano)
    └── :8081 ──► /srv/pxe (file browser)
```

### PXE Boot Integration

The `02-pxe.conf` dnsmasq drop-in enables PXE boot services directly from the Pi-hole DHCP server:

- **Client architecture matching:** BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`).
- **Raspberry Pi detection:** MAC address patterns (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged as `rpi` and excluded from netboot.xyz PXE boot.
- **TFTP:** Enabled with root at `/opt/infra/pxe`.
- **Boot files:** Non-RPi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) from `192.168.1.2`.

### Key Ports Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `67` | DHCP server | UDP |
| `80` | Caddy reverse proxy | HTTP |
| `69` | TFTP (PXE) | UDP |
| `8080` | Pi-hole admin (via Caddy default) | HTTP |
| `8081` | PXE file browser | HTTP |
| `8090` | Raphael tunnel endpoint | SSH-forwarded |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:42 PM EST.*
