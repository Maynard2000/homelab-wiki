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

The playbook defines an `autossh_tunnels` variable that creates a persistent SSH tunnel named `raphael-tunnel`. This tunnel forwards local port `8090` on the Pi-hole host to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. Caddy then reverse-proxies `raphael.home` to `host.docker.internal:8090`, completing the chain: browser → Pi-hole DNS → Caddy → autossh tunnel → ai-master.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh VPN access to the homelab. It allows remote devices to reach services on the `192.168.1.x` network without exposing ports to the internet.

### PXE Boot Support (dnsmasq drop-ins)

The playbook deploys two custom `dnsmasq.d` drop-in files:

- **`02-pxe.conf`** — Configures PXE boot for BIOS and UEFI clients. It matches client architectures (BIOS arch `0`, EFI x86-64 arch `7`/`9`), identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`), enables TFTP from `/opt/infra/pxe`, and serves `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (UEFI) to non-RPi clients.
- **`05-raphael-dns.conf`** — A simple `address=/raphael.home/192.168.1.2` entry ensuring `raphael.home` resolves locally.

---

## 3. How It Is Deployed & Wired Together

### Directory Structure

The playbook creates this layout under `/opt/infra/`, all owned by `maynard:maynard` with mode `0755`:

| Path | Purpose |
|---|---|
| `/opt/infra/` | Root infrastructure directory |
| `/opt/infra/caddy/` | Caddyfile and deployment root |
| `/opt/infra/caddy/data/` | Caddy runtime data (certs, etc.) |
| `/opt/infra/caddy/config/` | Caddy configuration |
| `/opt/infra/pxe/` | TFTP root for PXE boot files |

### DNS → Proxy → Backend Data Flow

```
Client browser
  │
  ▼  DNS query for *.home
Pi-hole (192.168.1.2:53)
  │  resolves all .home names → 192.168.1.2
  ▼
Caddy (192.168.1.2:80)
  │  routes by Host header
  ├─ pihole.home    → host.docker.internal:8080  (Pi-hole admin)
  ├─ jellyfin.home  → 192.168.1.10:8096          (Jellyfin)
  ├─ immich.home    → 192.168.1.10:2283          (Immich)
  ├─ raphael.home   → host.docker.internal:8090  (autossh → ai-master)
  ├─ wiki.home      → 192.168.1.116:8080         (orin-nano)
  └─ :8081          → /srv/pxe file_server browse
```

### Ansible Task Sequence

The playbook (`pihole.yml`) executes these steps in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true` so Pi-hole v6 reads `/etc/dnsmasq.d/`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` with all five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/` (root:root, `0644`); triggers a `pihole-FTL` restart via handler.
6. **Create directory structure** — Ensures `/opt/infra/`, `/opt/infra/caddy/`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` exist with correct ownership.
7. **Deploy Caddyfile** — Writes the Caddyfile to `/opt/infra/caddy/Caddyfile`; triggers a Caddy reload via handler.
8. **Configure autossh tunnels** — Sets up the `raphael-tunnel` on port `8090` to `ai-master`.

### Key Variables

| Variable | Value | Role |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | This host |
| `family_apps_ip` | `192.168.1.10` | Jellyfin & Immich backend |
| `ai_master_ip` | `192.168.1.102` | autossh tunnel target |
| `tunnel_user` | `maynard` | SSH user for tunnels |
| `raphael_auth_user` / `raphael_auth_hash` | (from `secrets.yml`) | Basic auth for `raphael.home` |

Secrets are loaded from `../vars/secrets.yml` via `vars_files`, keeping credentials out of the playbook itself.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:51 AM EST.*
