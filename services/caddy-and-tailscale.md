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

The `autossh_tunnels` variable defines one tunnel:

| Tunnel Name | Description | Local Port | Remote Target |
|---|---|---|---|
| `raphael-tunnel` | SSH Tunnel to Raphael Web Runner on ai-master | `8090` | `ai_master_ip` (`192.168.1.102`) |

This tunnel forwards local port `8090` on the Pi-hole box to the Raphael web runner on `ai-master`. Caddy then proxies `raphael.home` to `host.docker.internal:8090`, which routes through the tunnel. The `raphael.home` virtual host is additionally protected by HTTP Basic Auth (`basic_auth` with credentials from `secrets.yml`).

### Tailscale (Mesh VPN)

Tailscale is installed via `apt` and provides WireGuard-based mesh networking. It allows the operator to reach the Pi-hole host (and by extension the entire `192.168.1.0/24` LAN) from anywhere without port forwarding or a traditional VPN concentrator.

### PXE Boot Support (dnsmasq Drop-in)

The playbook deploys a `02-pxe.conf` dnsmasq drop-in that turns Pi-hole's DHCP into a PXE boot server:

- **Architecture matching:** Detects BIOS (`option:client-arch,0`), EFI x86-64 (`option:client-arch,7` and `9`).
- **Raspberry Pi exclusion:** MAC address patterns (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged as `rpi` and excluded from netboot.xyz boot.
- **TFTP:** Enabled with root at `/opt/infra/pxe`.
- **Boot files:** Non-RPi BIOS clients get `netboot.xyz.kpxe`; EFI clients get `netboot.xyz.efi`.

A second drop-in, `05-raphael-dns.conf`, adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

---

## 3. How It Is Deployed & Wired Together

### Directory Structure

The playbook creates this layout under `/opt/infra/`, all owned by `maynard:maynard` with mode `0755`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile          # reverse proxy config (0644)
│   ├── data/              # Caddy TLS/state data
│   └── config/            # Caddy runtime config
└── pxe/                   # TFTP root for PXE boot files
```

### Ansible Task Flow

The `pihole.yml` playbook executes in this order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with the five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/` (root-owned, `0644`). Notifies handler `Restart pihole-FTL`.
6. **Create directory structure** — Ensures `/opt/infra`, `/opt/infra/caddy/{data,config}`, `/opt/infra/pxe` exist.
7. **Deploy Caddyfile** — Writes the reverse proxy config to `/opt/infra/caddy/Caddyfile`. Notifies handler `Reload Caddy`.

### Traffic Flow Diagram

```
Client Device
    │
    ▼  DNS query for *.home
Pi-hole (192.168.1.2:53)
    │  resolves all .home → 192.168.1.2
    ▼
Caddy (192.168.1.2:80, Docker)
    │
    ├── pihole.home ──────► host.docker.internal:8080 (Pi-hole admin)
    ├── jellyfin.home ────► 192.168.1.10:8096
    ├── immich.home ──────► 192.168.1.10:2283
    ├── raphael.home ─────► host.docker.internal:8090
    │       │                      │
    │       │ (basic_auth)         │ (autossh tunnel)
    │       │                      ▼
    │       │              ai-master:192.168.1.102
    │       │              Raphael Web Runner
    ├── wiki.home ────────► 192.168.1.116:8080 (orin-nano)
    └── :8081 ────────────► /srv/pxe (file_server browse)
```

### Key Variables

| Variable | Value | Role |
|---|---|---|
| `pihole_ip` | `192.168.1.2` | This host |
| `family_apps_ip` | `192.168.1.10` | Jellyfin & Immich backend |
| `ai_master_ip` | `192.168.1.102` | autossh tunnel target |
| `tunnel_user` | `maynard` | SSH user for tunnels & file ownership |
| `raphael_auth_user` / `raphael_auth_hash` | from `secrets.yml` | Basic auth for `raphael.home` |

### Secrets

The playbook loads `../vars/secrets.yml` via `vars_files`. This supplies the `raphael_auth_user` and `raphael_auth_hash` variables used in the Caddyfile's `basic_auth` block for `raphael.home`.

### Handlers

Two handlers ensure services pick up config changes:

- **Restart pihole-FTL** — triggered by dnsmasq drop-in changes.
- **Reload Caddy** — triggered by Caddyfile changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:30 PM EST.*
