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

### autossh (Persistent SSH Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole box to remote AI nodes. The playbook defines these tunnels as a variable list:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai_master_ip` (`192.168.1.102`) |

The tunnel user is `maynard`. This means Caddy can reach the Raphael web runner at `host.docker.internal:8090` — the autossh tunnel forwards port `8090` on the Pi-hole host to the remote service on `ai-master`.

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh networking. It allows the homelab nodes to reach each other over an encrypted overlay network, enabling access from outside the local LAN without port forwarding or exposed public endpoints.

### PXE Boot Support (dnsmasq Drop-in)

The playbook also configures PXE boot via dnsmasq drop-in files. The `02-pxe.conf` file:

- **Matches client architectures**: BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`).
- **Identifies Raspberry Pi devices** by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- **Enables TFTP** with root at `/opt/infra/pxe`.
- **Serves netboot.xyz** to non-RPi devices: `netboot.xyz.kpxe` for BIOS, `netboot.xyz.efi` for EFI.
- **Shows a PXE prompt** ("Raspberry Pi Boot") for Pi devices.

A second drop-in, `05-raphael-dns.conf`, adds a redundant DNS entry: `address=/raphael.home/192.168.1.2`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Pipeline

Everything is driven by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `pihole` (from inventory)
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets:** loaded from `../vars/secrets.yml` (contains `raphael_auth_user`, `raphael_auth_hash`, etc.)
- **Key variables:**

| Variable | Value | Purpose |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | The Pi-hole host itself |
| `family_apps_ip` | `192.168.1.10` | Jellyfin/Immich backend |
| `ai_master_ip` | `192.168.1.102` | Remote AI node for tunnels |
| `tunnel_user` | `maynard` | SSH user for autossh |

### Task Flow (Ordered)

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Configure local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` with all five `.home` entries.
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/` (mode `0644`, root-owned). Notifies handler `Restart pihole-FTL`.
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` — all owned by `maynard:maynard`, mode `0755`.
7. **Deploy Caddyfile** — written to `/opt/infra/caddy/Caddyfile` with the full reverse-proxy config. Notifies handler `Reload Caddy`.
8. **Download Alpine Linux** — the playbook includes a task to download Alpine Linux (for PXE boot support).

### Data Flow Diagram

```
Client Device
    │
    ▼ (DNS query for *.home)
Pi-hole (192.168.1.2:53)
    │  resolves all .home → 192.168.1.2
    ▼
Caddy (192.168.1.2:80, Docker)
    │  routes by hostname
    ├── pihole.home ──► host.docker.internal:8080 (Pi-hole admin)
    ├── jellyfin.home ──► 192.168.1.10:8096
    ├── immich.home ──► 192.168.1.10:2283
    ├── raphael.home ──► host.docker.internal:8090
    │                         │
    │                         ▼ (autossh tunnel)
    │                    ai-master (192.168.1.102)
    ├── wiki.home ──► 192.168.1.116:8080 (orin-nano)
    └── :8081 ──► /srv/pxe (file_server browse)
```

### Key Wiring Details

- **`host.docker.internal`** allows the Caddy container to reach services running directly on the Pi-hole host (Pi-hole admin on `:8080`, Raphael tunnel on `:8090`).
- **Raphael auth** is protected by HTTP Basic Auth (`basic_auth` directive in Caddyfile), with credentials sourced from `secrets.yml`.
- **Handlers** ensure idempotent restarts: `Restart pihole-FTL` fires when dnsmasq configs change; `Reload Caddy` fires when the Caddyfile changes.
- **Tailscale** operates at the network layer independently, providing an encrypted mesh overlay that complements the LAN-based routing above.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:04 AM EST.*
