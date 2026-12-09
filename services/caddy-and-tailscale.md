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

| Hostname | Backend Target |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.99:8080` |

The `raphael.home` route is protected by HTTP Basic Auth (credentials stored in `secrets.yml`). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### autossh (Persistent Tunnels)

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection from the Pi-hole host to the `ai-master` node (`192.168.1.102`), forwarding local port `8090`. This is how Caddy reaches the Raphael web runner service running on the AI master without exposing it directly on the LAN.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based mesh networking, enabling secure remote access to the homelab without port forwarding.

---

## 3. How It's Wired Together

### Deployment Flow

The playbook (`pihole.yml`) executes these steps in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — all `.home` entries via `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — PXE boot config (`02-pxe.conf`) and Raphael DNS override (`05-raphael-dns.conf`)
6. **Create directory structure** — `/opt/infra/caddy/`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe`
7. **Deploy Caddyfile** — written to `/opt/infra/caddy/Caddyfile` owned by `maynard`
8. **Start Caddy container** — Docker Compose with host networking

### Key Ports & Data Flows

- **Port 53** — Pi-hole DNS (all LAN clients point here)
- **Port 80** — Caddy reverse proxy (catches all `.home` HTTP traffic)
- **Port 8090** — autossh tunnel endpoint → forwarded to `ai-master` (`192.168.1.102`) Raphael service
- **Port 8080** — Raphael web runner on `ai-master` (local side of tunnel)

### PXE Boot Support

The `02-pxe.conf` dnsmasq drop-in enables TFTP serving from `/opt/infra/pxe` with PXE boot support for BIOS and EFI x86_64 clients. Raspberry Pi MAC addresses are matched separately for Pi-specific boot handling via `netboot.xyz`.

### Node Inventory (Referenced)

| Node | IP | Role |
|---|---|---|
| `pihole` | `192.168.1.2` | DNS, proxy, PXE |
| `family_apps` | `192.168.1.10` | Jellyfin, Immich |
| `ai_master` | `192.168.1.102` | Raphael, LLM inference |
| `wiki` | `192.168.1.99` | Wiki service |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:13 AM EST.*
