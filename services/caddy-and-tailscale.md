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

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (mode `0644`, owned by `maynard`). Caddy's data and config directories live at `/opt/infra/caddy/data` and `/opt/infra/caddy/config`. The `raphael.home` route is additionally protected by HTTP Basic Auth using credentials from `vars/secrets.yml`.

### autossh (Persistent SSH Tunnels)

Autossh maintains a resilient SSH tunnel from the Pi-hole box to `ai-master` (`192.168.1.102`). The playbook defines one tunnel:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai-master` (192.168.1.102) |

This tunnel exposes the Raphael web runner on `localhost:8090` of the Pi-hole box, which Caddy then proxies via `host.docker.internal:8090`. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based mesh VPN access to the homelab from outside the local network. It is installed via `apt` alongside the other packages.

### PXE Boot Support (dnsmasq Drop-ins)

The playbook deploys two custom `dnsmasq.d` configuration files:

**`02-pxe.conf`** — PXE boot infrastructure:
- Matches client architectures: BIOS (arch 0), EFI x86_64 (arch 7, 9)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- Shows a "Raspberry Pi Boot" prompt for RPi devices

**`05-raphael-dns.conf`** — Additional DNS pin:
- `address=/raphael.home/192.168.1.2` (redundant with the `dns.hosts` config but ensures resolution at the dnsmasq level)

---

## 3. How It Is Deployed & Wired Together

### Directory Structure

The playbook creates this layout under `/opt/infra/`, all owned by `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile          # Reverse proxy config (0644)
│   ├── data/              # Caddy TLS/state data
│   └── config/            # Caddy runtime config
└── pxe/                   # TFTP root for PXE boot files
```

### Playbook Execution Flow

The `pihole.yml` playbook runs these tasks in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt` (cache valid for 3600s).
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` with all five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/` (root-owned, mode `0644`). Notifies handler to restart `pihole-FTL`.
6. **Create directory structure** — Ensures `/opt/infra`, `/opt/infra/caddy/{data,config}`, `/opt/infra/pxe` exist with correct ownership.
7. **Deploy Caddyfile** — Writes the full reverse proxy config to `/opt/infra/caddy/Caddyfile`. Notifies handler to reload Caddy.

### Traffic Flow Diagram

```
Client Device
    │
    ▼ (DNS query for *.home)
Pi-hole (192.168.1.2:53)
    │  resolves all .home → 192.168.1.2
    ▼
Caddy (192.168.1.2:80, Docker)
    │  routes by Host header
    ├── pihole.home ──────► host.docker.internal:8080 (Pi-hole admin)
    ├── jellyfin.home ────► 192.168.1.10:8096
    ├── immich.home ──────► 192.168.1.10:2283
    ├── raphael.home ─────► host.docker.internal:8090 (Basic Auth)
    │       │
    │       ▼ (autossh tunnel)
    │   ai-master (192.168.1.102) — Raphael Web Runner
    ├── wiki.home ────────► 192.168.1.116:8080 (orin-nano)
    └── :8081 ────────────► /srv/pxe (file browse)
```

### Key Variables (from playbook)

| Variable | Value | Used For |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | Self-reference for DNS/PXE |
| `family_apps_ip` | `192.168.1.10` | Jellyfin & Immich backend |
| `ai_master_ip` | `192.168.1.102` | autossh tunnel target |
| `tunnel_user` | `maynard` | SSH tunnel & file ownership |
| `raphael_auth_user` / `raphael_auth_hash` | from `secrets.yml` | Basic auth on raphael.home |

### Handlers

- **Restart pihole-FTL** — triggered when dnsmasq drop-in files change.
- **Reload Caddy** — triggered when the Caddyfile changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:25 UTC.*
