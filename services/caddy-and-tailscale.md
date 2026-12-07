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

### autossh (Persistent Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole box to remote AI nodes. The playbook defines one tunnel:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `192.168.1.102` (ai-master) |

This is why Caddy proxies `raphael.home` to `host.docker.internal:8090` — the tunnel forwards port 8090 on the Pi-hole host to the Raphael web runner on `ai-master`. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh VPN access to the homelab from anywhere. It is managed independently of the other services but co-resides on the same host for convenience.

### PXE Boot Support (dnsmasq Drop-in)

The playbook also configures PXE boot via dnsmasq drop-in files:

- **`02-pxe.conf`**: Enables TFTP (`tftp-root=/opt/infra/pxe`), matches BIOS and EFI client architectures, identifies Raspberry Pi MAC addresses (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`), and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` to non-Pi clients.
- **`05-raphael-dns.conf`**: Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `pihole.yml` targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Tasks execute in order:

1. **Install packages** — `apt` installs `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true` so custom drop-ins are read.
3. **Configure upstream DNS** — `pihole-FTL --config dns.upstreams` set to `["1.1.1.1", "1.0.0.1"]`.
4. **Configure local DNS hosts** — `pihole-FTL --config dns.hosts` set to the five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/` (root:root, `0644`). Notifies handler `Restart pihole-FTL`.
6. **Create directory structure** — Ensures `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` all exist, owned by `maynard`.
7. **Deploy Caddyfile** — Templates the Caddyfile to `/opt/infra/caddy/Caddyfile` with all virtual host blocks. Notifies handler `Reload Caddy`.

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
    ├──► pihole.home    → host.docker.internal:8080 (Pi-hole admin)
    ├──► jellyfin.home  → 192.168.1.10:8096
    ├──► immich.home    → 192.168.1.10:2283
    ├──► raphael.home   → host.docker.internal:8090
    │                         │
    │                         ▼ (autossh tunnel)
    │                    ai-master (192.168.1.102)
    ├──► wiki.home      → 192.168.1.116:8080 (orin-nano)
    └──► :8081          → /srv/pxe (file browse)
```

### Key Ports Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `80` | Caddy reverse proxy | HTTP |
| `8080` | Pi-hole admin (host) | HTTP |
| `8081` | Caddy PXE file server | HTTP |
| `8090` | autossh tunnel → Raphael web runner | HTTP |
| `69` | TFTP (PXE boot) | UDP |

### Handlers

Two handlers ensure services pick up config changes:

- **`Restart pihole-FTL`** — triggered by dnsmasq drop-in changes.
- **`Reload Caddy`** — triggered by Caddyfile changes.

### Infrastructure Profile

Per `profile_infra.yaml`, the Pi-hole node is not listed as a standalone entry but its role is implicit through the playbook's `hosts: pihole` targeting. The `ai-master` (`192.168.1.102`) and `orin-nano` (`192.168.1.116`) are registered nodes that receive proxied traffic through Caddy's routing rules.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:11 AM EST.*
