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

### autossh (Persistent Tunnels)

The `autossh_tunnels` variable defines SSH tunnels that forward remote service ports to localhost. The primary tunnel is:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai_master_ip` (`192.168.1.102`) |

This is why Caddy can proxy `raphael.home` to `host.docker.internal:8090` — the autossh tunnel makes the remote Raphael web runner appear on localhost.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh networking, enabling remote access to the homelab without exposing ports to the internet.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

| Variable | Value | Purpose |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | The Pi-hole host itself |
| `family_apps_ip` | `192.168.1.10` | Backend for Jellyfin & Immich |
| `ai_master_ip` | `192.168.1.102` | Remote AI node (autossh target) |
| `tunnel_user` | `maynard` | SSH user for tunnels |

### Task Flow (in order)

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true` so custom drop-in files are read.
3. **Configure upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Configure local DNS hosts** — `pihole-FTL --config dns.hosts` with the five `.home` entries.
5. **Deploy dnsmasq drop-in files** — Two files are written to `/etc/dnsmasq.d/`:
   - `02-pxe.conf` — PXE boot configuration (see below).
   - `05-raphael-dns.conf` — Hard DNS pin: `address=/raphael.home/192.168.1.2`.
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` (all owned by `maynard`).
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile` with the reverse-proxy routing table.
8. **Notify handlers** — `Restart pihole-FTL` (on dnsmasq changes) and `Reload Caddy` (on Caddyfile changes).

### PXE Boot Configuration (`02-pxe.conf`)

The dnsmasq drop-in enables PXE booting with TFTP served from `/opt/infra/pxe`:

- **Client architecture matching**: BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`).
- **Raspberry Pi MAC detection**: Four MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged as `rpi` to exclude them from netboot.xyz.
- **Boot files**: Non-RPi BIOS clients get `netboot.xyz.kpxe`; EFI clients get `netboot.xyz.efi`, both served from `192.168.1.2`.
- **TFTP root**: `/opt/infra/pxe` with a "Raspberry Pi Boot" prompt.

### Data Flow Summary

```
Client Device
  → DNS query for *.home → Pi-hole (192.168.1.2) resolves to 192.168.1.2
  → HTTP request hits Caddy on :80
  → Caddy routes by hostname:
      pihole.home  → host.docker.internal:8080 (Pi-hole admin)
      jellyfin.home → 192.168.1.10:8096
      immich.home  → 192.168.1.10:2283
      raphael.home → host.docker.internal:8090 (autossh tunnel → 192.168.1.102)
      wiki.home    → 192.168.1.116:8080 (orin-nano)
      :8081        → /srv/pxe file browser
```

The `raphael.home` route also enforces `basic_auth` using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`), adding an authentication layer before the request reaches the web runner.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:32 UTC.*
