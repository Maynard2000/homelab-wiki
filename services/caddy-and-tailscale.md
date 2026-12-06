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

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (mode `0644`, owned by `maynard`). Caddy's data and config directories live at `/opt/infra/caddy/data` and `/opt/infra/caddy/config`. The `raphael.home` route is additionally protected by HTTP Basic Auth (`basic_auth`) using credentials from `vars/secrets.yml`.

### autossh (Persistent SSH Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole box to remote AI nodes. The playbook defines tunnel specs as a list variable:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai_master_ip` (`192.168.1.102`) |

The tunnel user is `maynard`. The local port `8090` is what Caddy proxies `raphael.home` to via `host.docker.internal:8090`. This means a browser hitting `raphael.home` flows: **DNS → Pi-hole → Caddy → autossh tunnel → Raphael web runner on ai-master**.

### Tailscale (Mesh VPN)

Tailscale is installed as a package and provides WireGuard-based mesh networking. It allows the homelab nodes to reach each other over an encrypted overlay network, enabling access from outside the LAN without exposing ports on the router.

### PXE Boot Support (dnsmasq drop-in)

The playbook also configures PXE boot via dnsmasq drop-in files:

- **`02-pxe.conf`**: Enables TFTP (`tftp-root=/opt/infra/pxe`), matches client architectures (BIOS, EFI x86_64), identifies Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`), and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` to non-Pi clients.
- **`05-raphael-dns.conf`**: Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

---

## 3. How It's Deployed & Wired Together

### Directory Structure

The playbook creates this layout under `/opt/infra/`, all owned by `maynard:maynard` with mode `0755`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile          # Reverse proxy config (0644)
│   ├── data/              # Caddy TLS/state data
│   └── config/            # Caddy runtime config
└── pxe/                   # TFTP root for PXE boot files
```

### Ansible Task Flow

The playbook (`pihole.yml`) executes these steps in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` with the five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers `Restart pihole-FTL` handler.
6. **Create `/opt/infra` directories** — Ensures Caddy and PXE paths exist.
7. **Deploy Caddyfile** — Writes the reverse proxy config to `/opt/infra/caddy/Caddyfile`, triggers `Reload Caddy` handler.

### Traffic Flow Diagram

```
Client Browser
    │
    ▼  DNS query for jellyfin.home
Pi-hole (192.168.1.2:53)
    │  resolves to 192.168.1.2
    ▼
Caddy (192.168.1.2:80, Docker)
    │  routes by Host header
    ├──► jellyfin.home  → 192.168.1.10:8096
    ├──► immich.home    → 192.168.1.10:2283
    ├──► wiki.home      → 192.168.1.116:8080
    ├──► raphael.home   → host.docker.internal:8090
    │         │
    │         ▼  (autossh tunnel)
    │    ai-master (192.168.1.102) — Raphael Web Runner
    └──► pihole.home    → host.docker.internal:8080
```

### Key Variables (from playbook)

| Variable | Value | Role |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | This host |
| `family_apps_ip` | `192.168.1.10` | Jellyfin & Immich backend |
| `ai_master_ip` | `192.168.1.102` | autossh tunnel target |
| `tunnel_user` | `maynard` | SSH user for tunnels |
| `pihole_upstreams` | `["1.1.1.1", "1.0.0.1"]` | Cloudflare DNS |

Secrets (auth hashes, etc.) are loaded from `../vars/secrets.yml` via `vars_files`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:21 UTC.*
