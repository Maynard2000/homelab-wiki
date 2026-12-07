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

This tunnel forwards local port `8090` on the Pi-hole box to the Raphael web runner on `ai-master`. Caddy then proxies `raphael.home` to `host.docker.internal:8090`, which lands on this tunnel. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh networking. It allows remote access to the homelab without exposing ports on the router.

### PXE Boot Support (dnsmasq drop-in)

The file `02-pxe.conf` configures DHCP options for network booting:

- **BIOS clients** (arch 0) receive `netboot.xyz.kpxe`
- **EFI x86_64 clients** (arch 7, 9) receive `netboot.xyz.efi`
- **Raspberry Pi MACs** (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are tagged as `rpi` and excluded from netboot.xyz (they get a "Raspberry Pi Boot" TFTP prompt instead)
- TFTP root is `/opt/infra/pxe`

The file `05-raphael-dns.conf` adds a redundant dnsmasq-level DNS entry: `address=/raphael.home/192.168.1.2`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

Everything is driven by `pihole.yml`:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` to `["1.1.1.1","1.0.0.1"]`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with the five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, then notify handler `Restart pihole-FTL`.
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` (all owned by `maynard`).
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile`, then notify handler `Reload Caddy`.

### Data Flow Diagram

```
Client on LAN
  │
  ├─ DNS query for *.home ──► Pi-hole (192.168.1.2:53)
  │                              │
  │                              ├─ .home entries ──► 192.168.1.2 (self)
  │                              └─ everything else ──► Cloudflare 1.1.1.1
  │
  ├─ HTTP :80 ──► Caddy (Docker, port 80)
  │                  │
  │                  ├─ pihole.home ──► host.docker.internal:8080 (Pi-hole admin)
  │                  ├─ jellyfin.home ──► 192.168.1.10:8096
  │                  ├─ immich.home ──► 192.168.1.10:2283
  │                  ├─ raphael.home ──► host.docker.internal:8090
  │                  │                      │
  │                  │                      └─ autossh tunnel ──► ai-master (192.168.1.102)
  │                  ├─ wiki.home ──► 192.168.1.116:8080 (orin-nano)
  │                  └─ :8081 ──► /srv/pxe (file_server browse)
  │
  └─ DHCP/PXE boot ──► Pi-hole dnsmasq
                         │
                         ├─ BIOS/EFI x86 ──► netboot.xyz (TFTP from 192.168.1.2)
                         └─ Raspberry Pi MACs ──► "Raspberry Pi Boot" prompt
```

### Key Variables (from `pihole.yml`)

| Variable | Value | Role |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | This host |
| `family_apps_ip` | `192.168.1.10` | Jellyfin & Immich backend |
| `ai_master_ip` | `192.168.1.102` | autossh tunnel target |
| `tunnel_user` | `maynard` | SSH & file ownership user |

### Secrets

The playbook loads `../vars/secrets.yml` for sensitive values including `raphael_auth_user` and `raphael_auth_hash` (used in Caddy's `basic_auth` block for `raphael.home`).

---

## Summary

The `pihole` host is the homelab's front door. Pi-hole resolves all `.home` names to itself, Caddy reverse-proxies each hostname to the correct backend (local, LAN, or tunneled), autossh maintains a persistent tunnel to `ai-master` for the Raphael web runner, and Tailscale provides remote mesh access. PXE boot support is layered on via dnsmasq drop-ins, serving netboot.xyz to x86 clients and a custom prompt to Raspberry Pis. All configuration is declarative, version-controlled, and reproducible from a single Ansible playbook.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:16 UTC.*
