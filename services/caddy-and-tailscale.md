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

The `autossh_tunnels` variable defines one tunnel:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai_master_ip` (`192.168.1.102`) |

This forwards `localhost:8090` on the Pi-hole box to the Raphael web runner on the AI master node. Caddy's `raphael.home` vhost proxies to `host.docker.internal:8090`, which reaches this tunnel. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh networking. It allows remote access to the homelab without exposing ports to the internet.

### PXE Boot Service (dnsmasq drop-ins)

The playbook deploys two `dnsmasq.d` drop-in files:

**`02-pxe.conf`** — Configures PXE boot for network provisioning:
- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- Sets a "Raspberry Pi Boot" PXE prompt.

**`05-raphael-dns.conf`** — A redundant DNS pin:
- `address=/raphael.home/192.168.1.2` — ensures `raphael.home` always resolves to the Pi-hole box at the dnsmasq level.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

The playbook `pihole.yml` targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. The task sequence is:

1. **Install packages** — `apt` installs `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true` ensures Pi-hole reads `/etc/dnsmasq.d/`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with the five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/` (root, `0644`). Notifies handler `Restart pihole-FTL`.
6. **Create directory structure** — Ensures `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` exist, all owned by `maynard:maynard` (`0755`).
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile`. Notifies handler `Reload Caddy`.

### Data Flow Diagram

```
Client Device
    │
    ▼ (DNS query for *.home)
Pi-hole (192.168.1.2:53)
    │  resolves all .home → 192.168.1.2
    ▼
Caddy (192.168.1.2:80, Docker)
    │  routes by Host header
    ├── pihole.home    → host.docker.internal:8080 (Pi-hole admin)
    ├── jellyfin.home  → 192.168.1.10:8096
    ├── immich.home    → 192.168.1.10:2283
    ├── raphael.home   → host.docker.internal:8090
    │                         │
    │                         ▼ (autossh tunnel)
    │                    ai-master (192.168.1.102)
    ├── wiki.home      → 192.168.1.116:8080 (orin-nano)
    └── :8081          → /srv/pxe (file_server browse)
```

### Key Ports Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `67` | DHCP server | UDP |
| `69` | TFTP (PXE) | UDP |
| `80` | Caddy HTTP reverse proxy | TCP |
| `8080` | Pi-hole admin (host-local) | TCP |
| `8081` | PXE file browser | TCP |
| `8090` | autossh tunnel → Raphael web runner | TCP |

### Handlers

- **`Restart pihole-FTL`** — triggered by dnsmasq drop-in changes.
- **`Reload Caddy`** — triggered by Caddyfile changes.

### Key Variables

| Variable | Value | Role |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | This host |
| `family_apps_ip` | `192.168.1.10` | Jellyfin/Immich backend |
| `ai_master_ip` | `192.168.1.102` | Raphael web runner target |
| `tunnel_user` | `maynard` | SSH tunnel and file ownership user |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:54 UTC.*
