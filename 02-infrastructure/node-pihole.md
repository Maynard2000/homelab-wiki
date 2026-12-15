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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant. Additional entries include `telemetry.maynard-homelab.dev` and `kanban-dev.home`.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi` to exclude from x86 netboot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients.

**`05-raphael-dns.conf`** — Explicit address override:

- `address=/raphael.home/192.168.1.2` — ensures Raphael resolves locally regardless of Pi-hole blocklists.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and uses these key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Playbook Task Flow

1. **Install packages** — apt with cache refresh (3600s TTL).
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Ensure directory structure** — create `/opt/infra` tree owned by `maynard`.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, providing the homelab's AI interface access through the Pi-hole node.

### Network Wiring Summary

| Port | Protocol | Service |
|------|----------|---------|
| 53 | UDP/TCP | DNS (Pi-hole FTL) |
| 80 | TCP | HTTP (Caddy reverse proxy) |
| 8090 | TCP | SSH tunnel → Raphael |
| 69 | UDP | TFTP (PXE boot) |

### Drift Detection

Per `profile_infra.yaml`, all three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected. Both services (`pihole-FTL`, `caddy`) are defined as enabled and detected as running. Status is `active` across all state dimensions with **zero drift**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PXE** | Preboot Execution Environment — protocol for booting machines over the network without a local OS |
| **TFTP** | Trivial File Transfer Protocol — simple UDP file transfer used by PXE to download boot images |
| **DNS** | Domain Name System — translates human-readable domain names to IP addresses |
| **FTL** | Forked The Lighttpd — Pi-hole's core DNS engine (renamed from its original lighttpd base) |
| **dnsmasq** | Lightweight DNS/DHCP server embedded inside Pi-hole for local resolution and DHCP |
| **UEFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; EFI x86_64 is `client-arch 7` |
| **BIOS** | Basic Input/Output System — legacy firmware interface; `client-arch 0` |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling |
| **autossh** | Wrapper around SSH that automatically reconnects if the tunnel drops |
| **TTL** | Time To Live — in apt context, how long before package cache is considered stale |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **Sinkhole** | Network technique where DNS queries for unwanted domains are blocked (returned as NXDOMAIN) |
| **netboot.xyz** | Project providing network-bootable images for multiple OS installers via PXE |
| **Caddy** | Web server supporting automatic HTTPS and reverse proxy configuration |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:33 AM EST.*
