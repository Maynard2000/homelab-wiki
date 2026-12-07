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

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (mode `0644`, owned by `maynard`). Caddy's data and config directories live at `/opt/infra/caddy/data` and `/opt/infra/caddy/config`. The `raphael.home` route is additionally protected by HTTP Basic Auth using credentials stored in `vars/secrets.yml`.

### autossh (Persistent SSH Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole box to remote nodes. The playbook defines one tunnel:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai-master` (`192.168.1.102`) |

This tunnel forwards local port `8090` on the Pi-hole box to the Raphael web runner on `ai-master`. Caddy then proxies `raphael.home` to `host.docker.internal:8090`, making the remote service accessible via the local reverse proxy. The tunnel user is `maynard`.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh VPN access to the homelab. It is installed via `apt` and allows remote access to services without exposing them to the internet.

### PXE Boot Support (dnsmasq drop-ins)

The playbook deploys two custom `dnsmasq.d` configuration files:

**`02-pxe.conf`** — PXE boot infrastructure:
- Matches client architectures: BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`)
- Identifies Raspberry Pi devices by MAC address prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- Shows a "Raspberry Pi Boot" prompt for RPi devices

**`05-raphael-dns.conf`** — Additional DNS pin:
- `address=/raphael.home/192.168.1.2` — ensures `raphael.home` resolves locally at the dnsmasq level

---

## 3. How It Is Deployed & Wired Together

### Directory Structure

The playbook creates this layout under `/opt/infra/`, all owned by `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile          # Reverse proxy config (mode 0644)
│   ├── data/              # Caddy TLS/state data
│   └── config/            # Caddy runtime config
└── pxe/                   # TFTP root for PXE boot files
```

### Deployment Flow

1. **Package install** — `apt` installs `autossh`, `docker.io`, `docker-compose`, `tailscale` (cache valid for 3600s).
2. **Pi-hole v6 configuration** — Three `pihole-FTL --config` commands enable `/etc/dnsmasq.d` loading, set upstream DNS to Cloudflare, and register local DNS host entries.
3. **dnsmasq drop-ins** — Custom `.conf` files are copied to `/etc/dnsmasq.d/` (root-owned, mode `0644`). Changes trigger a `Restart pihole-FTL` handler.
4. **Directory scaffolding** — `/opt/infra/`, `/opt/infra/caddy/`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, and `/opt/infra/pxe` are created with mode `0755`.
5. **Caddyfile deployment** — The Caddyfile is written to `/opt/infra/caddy/Caddyfile`. Changes trigger a `Reload Caddy` handler.
6. **autossh tunnel** — The `raphael-tunnel` is configured to forward local port `8090` to the Raphael web runner on `ai-master`.

### Request Flow (Example: `wiki.home`)

```
Browser → DNS query for wiki.home
        → Pi-hole resolves to 192.168.1.2
        → HTTP request hits Caddy on :80
        → Caddy matches Host: wiki.home
        → reverse_proxy → 192.168.1.116:8080 (orin-nano)
        → Response returned to browser
```

### Request Flow (Example: `raphael.home`)

```
Browser → DNS query for raphael.home
        → Pi-hole resolves to 192.168.1.2 (via dns.hosts + 05-raphael-dns.conf)
        → HTTP request hits Caddy on :80
        → Caddy matches Host: raphael.home
        → Basic Auth challenge (credentials from secrets.yml)
        → reverse_proxy → host.docker.internal:8090
        → autossh tunnel forwards to ai-master (192.168.1.102):8090
        → Raphael web runner responds
```

### Key Variables

| Variable | Value | Role |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | This host |
| `family_apps_ip` | `192.168.1.10` | Jellyfin/Immich backend |
| `ai_master_ip` | `192.168.1.102` | autossh tunnel target |
| `tunnel_user` | `maynard` | SSH user for tunnels & file ownership |
| `raphael_auth_user` / `raphael_auth_hash` | (from `secrets.yml`) | Basic Auth for `raphael.home` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:26 AM EST.*
