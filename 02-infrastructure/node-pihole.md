# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node (`192.168.1.2`) is the homelab's network infrastructure gateway, handling three critical roles:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a native service host with Docker available for auxiliary workloads. It acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

Architecture is straightforward:

- **Pi-hole FTL** handles DNS on port 53.
- **Caddy** handles HTTP on port 80.
- **dnsmasq drop-in configs** extend Pi-hole's built-in dnsmasq for PXE boot and custom DNS records.
- An **autossh tunnel** provides access to the Raphael web runner on `ai-master` via port 8090.

**Status:** `active` — defined, detected, and future states all align. Drift: **none**.

## 2. Configuration & Components

### DNS Configuration

Pi-hole v6 is configured via CLI (`pihole-FTL --config`) rather than legacy config files:

- **Upstream DNS:** `1.1.1.1`, `1.0.0.1`
- **Local DNS hosts** (all resolve to `192.168.1.2`):

| FQDN | Purpose |
|------|---------|
| `pihole.home` | This node |
| `jellyfin.home` | Media server |
| `immich.home` | Photo management |
| `raphael.home` | AI/RAG interface |

| FQDN (cont.) | Purpose |
|--------------|---------|
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-In Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- Provides a PXE prompt for Raspberry Pi boot.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Forces `raphael.home` to resolve to `192.168.1.2`.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook ensures these packages are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN for remote access

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, managed by `autossh` for automatic reconnection.

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories:

- `/opt/infra/caddy/` — Caddy configuration
- `/opt/infra/caddy/data/` — Caddy data persistence
- `/opt/infra/pxe/` — PXE boot file root

## 3. Deployment & Wiring

### Ansible Playbook

The node is configured by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and uses these key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Key Tasks (ordered)

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`.

### Systemd Units

Both core services run as systemd units:

- `pihole-FTL.service` — DNS resolution on port 53
- `caddy.service` — HTTP reverse proxy on port 80

Both are set to `enabled` (start on boot) and confirmed `running` by discovery.

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected. No future roles are planned. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telephony Tools — the core engine of Pi-hole that handles DNS filtering and resolution |
| **PXE** | Preboot Execution Environment — a protocol that lets computers boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to send boot images |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current PCs for booting |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC boot (client-arch 0) |
| **MAC** | Media Access Control — a unique hardware address assigned to network interfaces |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **dnsmasq** | A lightweight DNS/DHCP server embedded inside Pi-hole; drop-in configs in `/etc/dnsmasq.d/` extend its behavior |
| **drift** | The difference between what's declared (intent) and what's actually running (reality); "none" means perfect alignment |
| **mesh VPN** | A peer-to-peer virtual network (here, Tailscale) that lets devices reach each other securely from anywhere |
| **sinkhole** | A

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:56 AM EST.*
