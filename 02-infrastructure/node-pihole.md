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

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi devices
- Pi devices get a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infrastructure dir |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP/PXE boot files |

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`.

Key tasks in order:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. This allows local access to the AI interface without exposing it externally.

### Systemd Units

Both core services run as native systemd units:

- `pihole-FTL.service` — DNS resolution on port 53
- `caddy.service` — HTTP reverse proxy on port 80

Both are set to `enabled` (start on boot) and confirmed `running` in detected state.

### Network Wiring

- The node listens on **port 53** (DNS) and **port 80** (HTTP) for the local network.
- TFTP is served from the same host for PXE boot traffic.
- Outbound DNS queries forward to Cloudflare resolvers.
- The autossh tunnel provides outbound connectivity to `ai-master` for Raphael access.

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined, detected, and have no future planned changes. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Forked The Lighttpd — the core engine of Pi-hole that handles DNS filtering and resolution |
| **PXE** | Preboot Execution Environment — a protocol that lets computers boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot files |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by newer computers for booting |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally for local name resolution |
| **autossh** | A program that automatically restarts SSH tunnels if they drop, ensuring persistent connectivity |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **Drift** | The difference between what's declared (intent) and what's actually running (reality); zero drift means perfect alignment |
| **Sinkhole** | In networking, a server that "swallows" unwanted traffic (ads/trackers) by returning a null response |
| **MAC prefix** | The first half of a device's hardware address, used here to identify Raspberry Pi devices by manufacturer |
| **netboot.xyz** | A project providing network-bootable images for various OSes, served here via PXE |
| **systemd** | The init system on modern Linux that manages services (start, stop, restart, enable on boot

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:34 AM EST.*
