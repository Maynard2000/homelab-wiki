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
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients via `dhcp-match`.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- Raspberry Pi clients get a dedicated boot prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, allowing local access to the AI interface through the pihole node.

### Directory Structure

The playbook ensures the following layout under `/opt/infra/`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy` | Caddy root |
| `/opt/infra/caddy/data` | Caddy data store |
| `/opt/infra/caddy/config` | Caddy config |
| `/opt/infra/pxe` | PXE/TFTP boot files |

All owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable dnsmasq.d loading:** `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS:** `pihole-FTL --config dns.upstreams` with JSON array.
4. **Set local DNS hosts:** `pihole-FTL --config dns.hosts` with JSON array.
5. **Deploy dnsmasq drop-ins:** Copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`.
6. **Create directory structure:** Ensures `/opt/infra/` tree exists with correct ownership.

### Profile Registration

The node is registered in `profile_infra.yaml` with all three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) defined and detected. No future roles are planned. Both services are defined as enabled and detected as running — zero drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Forked The Lighttpd — the core daemon of Pi-hole that handles DNS query processing and blocking. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE clients to download boot images. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server that Pi-hole uses internally for DNS resolution and local records. |
| **autossh** | A program that wraps SSH to automatically reconnect if the tunnel drops — used here for persistent port forwarding. |
| **Caddy** | A web server that also acts as a reverse proxy, routing HTTP requests to the correct backend service. |
| **Drift** | The difference between what's declared (defined) and what's actually running (detected) — zero drift means perfect alignment. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used for booting on UEFI-era hardware. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs, superseded by UEFI/EFI. |
| **MAC prefix** | The first half of a MAC address that identifies the hardware manufacturer — used here to detect Raspberry Pi devices. |
| **netboot.xyz** | A project providing network-bootable images for multiple OS installers via a single PXE menu. |
| **drop-in config** | A small configuration file placed in a directory (like `/etc/dnsmasq.d/`) that extends or overrides a larger service's settings. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:23 AM EST.*
