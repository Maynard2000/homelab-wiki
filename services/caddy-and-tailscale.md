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

The playbook defines an autossh tunnel configuration:

| Tunnel Name | Description | Local Port |
|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` |

This forwards port `8090` on the Pi-hole host to the Raphael web runner service on `ai-master` (`192.168.1.102`). The tunnel user is `maynard`. Caddy then proxies `raphael.home` to `host.docker.internal:8090`, which reaches the tunnel endpoint.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh networking. It allows remote access to the homelab without exposing ports to the internet.

### PXE Boot Support (dnsmasq Drop-in)

The playbook deploys a `02-pxe.conf` dnsmasq drop-in that enables PXE boot services:

- **Architecture matching:** Detects BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`).
- **Raspberry Pi MAC matching:** Identifies Pi devices by known MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- **TFTP root:** `/opt/infra/pxe`
- **Boot files:** Non-Pi BIOS clients get `netboot.xyz.kpxe`; non-Pi EFI clients get `netboot.xyz.efi`. Raspberry Pis get a custom "Raspberry Pi Boot" prompt.

A second drop-in `05-raphael-dns.conf` adds a direct dnsmasq address entry for `raphael.home` pointing to `192.168.1.2`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

Everything is driven by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

**Key playbook variables:**

| Variable | Value | Role |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | The Pi-hole host itself |
| `family_apps_ip` | `192.168.1.10` | Backend for Jellyfin & Immich |
| `ai_master_ip` | `192.168.1.102` | Target for autossh tunnel |
| `tunnel_user` | `maynard` | SSH user for tunnels and file ownership |

Secrets (e.g., `raphael_auth_user`, `raphael_auth_hash`) are loaded from `../vars/secrets.yml`.

### Task Sequence

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` with all `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`. Notifies handler to restart `pihole-FTL`.
6. **Create directory structure** — Ensures `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` all exist, owned by `maynard`.
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile` with full reverse-proxy config. Notifies handler to reload Caddy.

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
    │                    ai-master:192.168.1.102 (Raphael web runner)
    ├── wiki.home ──► 192.168.1.116:8080 (orin-nano)
    └── :8081 ──► /srv/pxe (file browser)
```

### Key Ports Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `67` | DHCP (dnsmasq) | UDP |
| `69` | TFTP (PXE) | UDP |
| `80` | Caddy HTTP reverse proxy | TCP |
| `8080` | Pi-hole admin (host-local) | TCP |
| `8081` | Caddy PXE file server | TCP |
| `8090` | autossh tunnel → Raphael | TCP |

### Handlers

The playbook uses two handlers triggered by `notify`:

- **Restart pihole-FTL** — Fired when dnsmasq drop-in files change.
- **Reload Caddy** — Fired when the Caddyfile changes.

This ensures idempotent re-runs only restart services when configuration actually changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:44 AM EST.*
