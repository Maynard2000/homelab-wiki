# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node (`192.168.1.2`) is the homelab's network infrastructure gateway, handling three critical roles:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a native service host with Docker available for auxiliary workloads. It acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

**Architecture at a glance:**

- **Pi-hole FTL** handles DNS on port 53 (systemd unit `pihole-FTL.service`).
- **Caddy** handles HTTP on port 80 (systemd unit `caddy.service`).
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
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Configs

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE boot server (TFTP, DHCP matching) |
| `05-raphael-dns.conf` | Explicit DNS for `raphael.home` |

The PXE config (`02-pxe.conf`) handles:

- **Client architecture matching:** BIOS (arch 0), EFI x86_64 (arch 7, 9)
- **Raspberry Pi MAC detection:** matches known RPi OUI prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- **TFTP root:** `/opt/infra/pxe`
- **Boot files:** `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI), served from `192.168.1.2`
- **RPi exclusion:** Raspberry Pis are tagged and excluded from standard netboot.xyz boot

### Reverse Proxy

Caddy runs as a systemd service on port 80, with its data directory at `/opt/infra/caddy/data`.

### SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master`, allowing local access to the AI interface.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Service Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| Raphael tunnel | 8090 | autossh | active |

### Directory Structure

Key paths managed by the playbook:

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infrastructure dir |
| `/opt/infra/caddy` | `maynard` | Caddy config |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |
| `/etc/dnsmasq.d/` | root | Drop-in DNS configs |

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. It performs:

1. **Package installation** — apt with cache refresh
2. **Pi-hole v6 config** — enables `/etc/dnsmasq.d` loading, sets upstreams
3. **dnsmasq drop-ins** — deploys PXE and Raphael DNS configs, notifies handler to restart `pihole-FTL`
4. **Directory scaffolding** — creates `/opt/infra` tree owned by `maynard`
5. **Autossh tunnel** — establishes persistent tunnel to `ai-master` on port 8090

Variables are sourced from `../vars/secrets.yml`. Key vars: `pihole_ip`, `ai_master_ip`, `tunnel_user`.

### Drift Status

All three roles (dns-sinkhole, reverse-proxy, pxe-boot-server) are defined and detected. No future roles planned. Drift: **none**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Timeout Logic — the core daemon of Pi-hole that handles DNS filtering and resolution |
| **PXE** | Preboot Execution Environment — a protocol that lets computers boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot files |
| **UEFI/EFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; UEFI boot files use `.efi` extension |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs |
| **OUI** | Organizationally Unique Identifier — the first 3 bytes of a MAC address that identify the hardware manufacturer |
| **MAC** | Media Access Control — a unique hardware identifier assigned to network interfaces |
| **autossh** | A program that wraps SSH and automatically reconnects if the connection drops — ideal for persistent tunnels |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs extend its behavior |
| **sinkhole** | A DNS technique where blocked domains resolve to nothing (or a dead address), effectively preventing access |
| **reverse proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend |
| **drift** | The difference between what's *defined* (intended config) and what's *detected* (actual running state) |
| **netboot.xyz** | A project providing network-bootable menus for installing various OSes — used here as the PXE boot payload |
| **systemd unit** | A service definition file that tells systemd (the init system) how to start/stop/manage a program |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:41 PM EST.*
