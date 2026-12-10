# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` host (`192.168.1.2`) is the homelab's network gateway node. It runs four tightly-coupled services: **Pi-hole** for DNS and DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account with `become: true`.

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

All resolve to the Pi-hole box itself because Caddy sits in front and reverse-proxies to the actual backend.

### Caddy (Reverse Proxy)

Caddy runs in Docker and listens on `:80`. It routes traffic by hostname to the correct backend:

| Virtual Host | Backend Target |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.99:8080` |

The `raphael.home` route is protected by HTTP Basic Auth (`basic_auth` block in the Caddyfile). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### autossh (SSH Tunnels)

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is what makes `host.docker.internal:8090` reachable from inside the Caddy container — the tunnel terminates on the Pi-hole host and Caddy hits it via the Docker host gateway.

### PXE Boot Server

A `dnsmasq.d` drop-in (`02-pxe.conf`) enables TFTP boot from `/opt/infra/pxe`. It serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI x86-64) to non-Raspberry-Pi clients, identified by MAC address exclusion (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`).

---

## 3. How It's Wired Together

### Directory Layout

The playbook creates this structure under `/opt/infra/`, all owned by `maynard`:

- `/opt/infra/caddy/` — Caddyfile, `data/`, `config/`
- `/opt/infra/pxe/` — TFTP boot images

### Data Flow

1. **Client** queries `jellyfin.home` → Pi-hole resolves to `192.168.1.2`
2. **Caddy** (Docker, port 80) matches the `Host` header and proxies to `192.168.1.10:8096`
3. For `raphael.home`, Caddy proxies to `host.docker.internal:8090` → **autossh tunnel** → `ai-master` (`192.168.1.102`)

### Key Variables (from playbook)

- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

### Profile Registration

In `profile_infra.yaml`, the `pihole` node is registered with its endpoint (IP, SSH port, FQDN), hardware specs (model, RAM, OS, init system, Docker availability), and service definitions including `pihole-FTL`. The node's roles and services show zero drift between defined intent and detected reality.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:14 PM EST.*
