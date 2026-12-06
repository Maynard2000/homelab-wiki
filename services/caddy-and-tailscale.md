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

The playbook defines an `autossh_tunnels` variable that creates persistent SSH tunnels. The primary tunnel is:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `192.168.1.102` (ai-master) |

This tunnel forwards local port `8090` on the Pi-hole box to the Raphael web runner on `ai-master` (`192.168.1.102`). Caddy then proxies `raphael.home` to `host.docker.internal:8090`, which reaches through the tunnel. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh VPN access to the homelab from outside the local network. It is managed independently of the other services but shares the same playbook run.

### PXE Boot (dnsmasq Drop-in)

The playbook deploys a `02-pxe.conf` dnsmasq drop-in that enables PXE booting. It matches client architectures (BIOS, EFI x86_64) and Raspberry Pi MAC addresses, then serves `netboot.xyz` boot images via TFTP from `/opt/infra/pxe`. A second drop-in `05-raphael-dns.conf` adds an explicit `address=/raphael.home/192.168.1.2` entry.

---

## 3. How It Is Deployed & Wired Together

### Playbook Structure

The entire setup lives in `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` (used for `raphael_auth_user` and `raphael_auth_hash` in the Caddyfile's basic auth block for `raphael.home`).

### Key Variables

| Variable | Value | Role |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | This host |
| `family_apps_ip` | `192.168.1.10` | Jellyfin & Immich backend |
| `ai_master_ip` | `192.168.1.102` | AI node (Raphael tunnel target) |
| `tunnel_user` | `maynard` | SSH user for autossh |

### Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` for all five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, then notifies a handler to restart `pihole-FTL`.
6. **Create directory structure** — Ensures `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, and `/opt/infra/pxe` exist, all owned by `maynard`.
7. **Deploy Caddyfile** — Writes the Caddyfile to `/opt/infra/caddy/Caddyfile` with all virtual host blocks, then notifies a handler to reload Caddy.
8. **Configure autossh tunnels** — Sets up the `raphael-tunnel` on port `8090` to `ai-master`.

### Data Flow Diagram

```
Client Device
  │
  ├─ DNS query for *.home ──► Pi-hole (192.168.1.2:53)
  │                            └─ resolves all .home → 192.168.1.2
  │
  ├─ HTTP :80 ──► Caddy (Docker, 192.168.1.2:80)
  │                 ├─ pihole.home    → host.docker.internal:8080 (Pi-hole admin)
  │                 ├─ jellyfin.home  → 192.168.1.10:8096
  │                 ├─ immich.home    → 192.168.1.10:2283
  │                 ├─ raphael.home   → host.docker.internal:8090 (autossh → ai-master)
  │                 ├─ wiki.home      → 192.168.1.116:8080 (orin-nano)
  │                 └─ :8081          → /srv/pxe (file browse)
  │
  └─ PXE boot ──► dnsmasq TFTP (192.168.1.2:69)
                    └─ serves netboot.xyz from /opt/infra/pxe
```

### Key Integration Points

- **Pi-hole → Caddy**: All `.home` DNS entries point to `192.168.1.2` so Caddy intercepts HTTP traffic and routes by `Host` header.
- **Caddy → autossh**: `raphael.home` proxies to `host.docker.internal:8090`, which is the local end of the autossh tunnel to `ai-master:8090`.
- **Caddy → family apps**: Jellyfin and Immich are proxied directly to `192.168.1.10` on their respective ports.
- **dnsmasq → PXE**: The `02-pxe.conf` drop-in enables TFTP serving from `/opt/infra/pxe` for network booting.
- **Raphael auth**: The `raphael.home` virtual host is protected with HTTP basic auth using credentials from `secrets.yml`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:18 UTC.*
