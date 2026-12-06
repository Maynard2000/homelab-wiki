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

The `raphael.home` route is protected with HTTP Basic Auth (`basic_auth` block using `raphael_auth_user` and `raphael_auth_hash` from `vars/secrets.yml`).

### autossh (Persistent SSH Tunnels)

Autossh maintains a resilient SSH tunnel from the Pi-hole box to `ai-master` (`192.168.1.102`). The playbook defines one tunnel:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai-master:8090` |

This is how Caddy reaches `host.docker.internal:8090` — the tunnel forwards port 8090 on the Pi-hole host to the Raphael web runner on `ai-master`. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking so all homelab nodes can reach each other securely from outside the LAN. It is installed via `apt` and managed as a system service.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Structure

The entire stack is provisioned by `homelab-iac/playbooks/pihole.yml`. Key variables:

| Variable | Value | Purpose |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | This host's LAN IP |
| `family_apps_ip` | `192.168.1.10` | Jellyfin/Immich backend |
| `ai_master_ip` | `192.168.1.102` | AI node (autossh target) |
| `tunnel_user` | `maynard` | SSH user for tunnels |

Secrets (auth hashes, etc.) are loaded from `../vars/secrets.yml`.

### Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true` so that drop-in configs in `/etc/dnsmasq.d/` are honored.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` with all five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Two files are written to `/etc/dnsmasq.d/`:
   - `02-pxe.conf` — PXE boot configuration (DHCP matches for BIOS/EFI architectures, Raspberry Pi MAC detection, TFTP root at `/opt/infra/pxe`, netboot.xyz boot files).
   - `05-raphael-dns.conf` — Explicit `address=/raphael.home/192.168.1.2` override.
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` — all owned by `maynard`.
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile` with the full reverse-proxy config.
8. **Run Caddy container** — Docker Compose launches Caddy with ports `80:80` and `8081:8081`, mounting the config and data directories.
9. **Configure autossh tunnels** — Systemd units are created for persistent SSH tunnels.
10. **Notify handlers** — Changes to dnsmasq configs trigger `Restart pihole-FTL`; Caddyfile changes trigger `Reload Caddy`.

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
    │                         │ (autossh tunnel)
    │                         ▼
    │                    ai-master:8090 (Raphael web runner)
    ├── wiki.home ──► 192.168.1.116:8080 (orin-nano)
    └── :8081 ──► /srv/pxe (file_server browse)
```

### PXE Boot Flow

The `02-pxe.conf` dnsmasq drop-in enables PXE booting:

- **BIOS clients** (non-RPi) receive `netboot.xyz.kpxe` via TFTP from `192.168.1.2`.
- **EFI x86_64 clients** (non-RPi) receive `netboot.xyz.efi`.
- **Raspberry Pi devices** (matched by MAC prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) get a custom "Raspberry Pi Boot" prompt.
- TFTP root is `/opt/infra/pxe`.

### Key Ports Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `67` | DHCP | UDP |
| `69` | TFTP (PXE) | UDP |
| `80` | Caddy HTTP | TCP |
| `8080` | Pi-hole admin (host-local) | TCP |
| `8081` | PXE file browser | TCP |
| `8090` | autossh tunnel → ai-master | TCP |

### profile_infra.yaml Context

The `profile_infra.yaml` file tracks node state across the homelab. The `pihole` node is not listed there (it's managed purely by the playbook), but related nodes like `orin-nano` (`192.168.1.116`) and `ai-master` (`192.168.1.102`) are registered with their services and roles. The wiki planner tool (`_wiki_planner.py`) watches `profile_infra.yaml` and the `pihole.yml` playbook for changes, triggering wiki regeneration when these services are modified.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:22 UTC.*
