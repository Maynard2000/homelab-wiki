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

Caddy runs in Docker and listens on `:80`. It routes traffic by hostname to the correct backend:

| Virtual Host | Backend Target |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.99:8080` |

The `raphael.home` route is protected by HTTP Basic Auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`). The catch-all `:80` block also proxies to `host.docker.internal:8080` (the Pi-hole admin dashboard).

### autossh (Persistent SSH Tunnels)

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port **8090** to the Raphael Web Runner on the `ai-master` node (`192.168.1.102`). This is what makes `raphael.home` reachable through Caddy. The tunnel runs under the `maynard` user and reconnects automatically on failure.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based mesh networking, allowing remote access to the homelab without exposing ports to the internet.

### PXE/TFTP Boot Service

A `dnsmasq` drop-in (`02-pxe.conf`) enables TFTP boot from `/opt/infra/pxe`. It serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI x86-64) to non-Raspberry-Pi clients, while Raspberry Pi MAC addresses are matched separately for Pi-specific boot flows.

---

## 3. How It's Wired Together

### Directory Layout

- `/opt/infra/caddy/Caddyfile` — reverse proxy config (owned by `maynard`)
- `/opt/infra/caddy/data/` — Caddy TLS/state persistence
- `/opt/infra/caddy/config/` — Caddy runtime config
- `/opt/infra/pxe/` — TFTP boot file root

### dnsmasq Drop-ins

| File | Role |
|---|---|
| `02-pxe.conf` | PXE/TFTP boot logic |
| `05-raphael-dns.conf` | Explicit `address=/raphael.home/192.168.1.2` |

### Traffic Flow

1. Client queries `wiki.home` → Pi-hole resolves to `192.168.1.2`
2. Request hits Caddy on `:80`
3. Caddy matches `http://wiki.home` and reverse-proxies to `192.168.1.99:8080` (OtterWiki)
4. For `raphael.home`, Caddy proxies to `localhost:8090`, which autossh tunnels to `ai-master` (`192.168.1.102`)

### Key Variables (from playbook)

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

### Playbook Execution Order

1. Install packages (`apt`)
2. Enable Pi-hole v6 `dnsmasq.d` loading
3. Set upstream DNS servers
4. Set local DNS host records
5. Deploy `dnsmasq.d` drop-in files → notify restart of `pihole-FTL`
6. Create `/opt/infra/` directory tree
7. Deploy Caddyfile
8. Configure autossh tunnel

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:04 PM EST.*
