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

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`), EFI x86-64 (`option:client-arch,7` and `9`)
- Identifies Raspberry Pi clients by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Pi clients get a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP/PXE boot files |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, authenticated as user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — ensures `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` exist with correct ownership
6. **Configure autossh tunnel** — establishes persistent tunnel to `ai-master` on port 8090

### Drift Detection

The `profile_infra.yaml` tracks three states:

- **Defined:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future:** none

All three roles are defined and detected with no drift. Both services (`pihole-FTL` on 53, `caddy` on 80) are confirmed running.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Faster Than Light — the core engine of Pi-hole that handles DNS query processing and blocking |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot files |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used for booting on UEFI systems |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting computers |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole embeds internally to handle DNS resolution |
| **autossh** | A program that wraps SSH to automatically reconnect if the tunnel drops — used for persistent port forwarding |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **Drift** | A mismatch between what is *defined* (intended config) and what is *detected* (actual running state) |
| **Sinkhole** | A DNS technique where blocked domains are routed to a dead end, preventing ads/trackers from loading |
| **MAC prefix** | The first half of a MAC address (hardware address), used here to identify Raspberry Pi devices by manufacturer |
| **netboot.xyz** | A project providing universal network boot menus that let you install various OSes over PXE |
| **systemd** | The init system and service manager on modern Linux; manages which services start at boot and stay running |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:42 AM EST.*
