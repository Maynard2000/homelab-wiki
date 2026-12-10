# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` node (`192.168.1.2`) is the homelab's network gateway. It runs four tightly-coupled services: **Pi-hole** for DNS/DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account with `become: true`.

Per `profile_infra.yaml`, the node carries three defined roles: **dns-sinkhole**, **reverse-proxy**, and **pxe-boot-server** — all confirmed as detected with zero drift.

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

All resolve to the Pi-hole box itself, where Caddy intercepts HTTP traffic and reverse-proxies to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs as a Docker container and listens on port `80`. Its `Caddyfile` is deployed to `/opt/infra/caddy/Caddyfile` and routes traffic as follows:

| Virtual Host | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.99:8080` |

The `raphael.home` route is protected with HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from secrets). The catch-all `:80` block also proxies to `host.docker.internal:8080`.

### autossh (Persistent Tunnels)

The playbook defines an autossh tunnel named **raphael-tunnel** that forwards local port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This makes the Raphael service reachable via Caddy at `raphael.home` without exposing it directly on the LAN.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based mesh networking, enabling remote access to the homelab without port forwarding. It operates independently of the other services but benefits from Pi-hole's DNS for name resolution.

### PXE Boot Server

The playbook also configures PXE boot via dnsmasq drop-ins (`02-pxe.conf`). It serves `netboot.xyz` images (BIOS and EFI) from a TFTP root at `/opt/infra/pxe`, with MAC-based detection for Raspberry Pi devices to skip standard PXE boot.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets the `piole` host group with `become: true`.
2. **Packages** are installed via `apt` (autossh, docker.io, docker-compose, tailscale).
3. **Pi-hole v6** is configured via `pihole-FTL --config` CLI commands for upstreams and local DNS hosts. The `misc.etc_dnsmasq_d` flag is enabled so custom drop-ins in `/etc/dnsmasq.d/` are loaded.
4. **dnsmasq drop-ins** are deployed: `02-pxe.conf` (PXE boot) and `05-raphael-dns.conf` (raphael.home → 192.168.1.2).
5. **Directory structure** is created under `/opt/infra/` owned by `maynard`.
6. **Caddyfile** is written to `/opt/infra/caddy/Caddyfile` and Caddy is launched as a Docker container.
7. **autossh** tunnel is established to `ai-master` (`192.168.1.102`) on port `8090`.

### Key Ports & Data Flow

- **Port 80** (Caddy) — all `.home` HTTP traffic enters here
- **Port 8080** (host.docker.internal) — Pi-hole dashboard / local services
- **Port 8090** (host.docker.internal) — Raphael Web Runner via autossh tunnel
- **Port 8096** (`192.168.1.10`) — Jellyfin media server
- **Port 2283** (`192.168.1.10`) — Immich photo server
- **Port 8080** (`192.168.1.99`) — OtterWiki

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Recent Changes

Recent commits renamed `pi4-worker-01` to `worker-01` in telemetry and inventory, added a `reset_sandbox` tool for immutable overlayroot resets, and wired a 180-second background hang-watchdog into task heartbeats.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:16 AM EST.*
