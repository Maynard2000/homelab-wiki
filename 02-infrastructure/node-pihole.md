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

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- RPi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP/PXE boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. It runs as user `maynard` via `autossh` for automatic reconnection.

### Ansible Playbook

The node is provisioned by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`).
2. Enable dnsmasq.d loading via `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. Set upstream DNS servers via `pihole-FTL --config dns.upstreams`.
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`).
5. Create `/opt/infra` directory structure.
6. Configure autossh tunnel.

Variables are sourced from `../vars/secrets.yml`. The playbook uses `pihole_ip: "192.168.1.2"` as the canonical address.

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected. No future roles are planned. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering and DHCP. |
| **PXE** | Preboot Execution Environment — a protocol that lets computers boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole embeds internally; drop-in configs extend its behavior. |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops — ideal for persistent tunnels. |
| **drift** | The difference between what's declared (intent) and what's actually running (reality). Zero drift = perfect alignment. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; required for UEFI-mode booting. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC boot (client-arch 0 in DHCP). |
| **reverse proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend. |
| **sinkhole** | In DNS context, a server that blocks (or redirects) unwanted domain queries — Pi-hole's ad-blocking function. |
| **Tailscale** | A mesh VPN that creates private networks between devices without complex firewall rules. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:33 AM EST.*
