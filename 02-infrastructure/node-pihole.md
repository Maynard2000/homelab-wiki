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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients from `192.168.1.2`.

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
| `/opt/infra/pxe` | — | PXE/TFTP boot files |

### Services

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and defines all variables inline (IPs, upstream DNS, host records, dnsmasq configs, autossh tunnels).

Key task flow:

1. **Install packages** — `apt` with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`.
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`.

### Ports & Network

| Port | Protocol | Service |
|------|----------|---------|
| 53 | UDP/TCP | Pi-hole FTL (DNS) |
| 80 | TCP | Caddy (HTTP) |
| 8090 | TCP | autossh tunnel → `ai-master` |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, using user `maynard`. This provides the homelab access to the AI/RAG interface without exposing it directly.

### Systemd Units

Both core services run as systemd units:

- `pihole-FTL.service` — DNS resolution, enabled at boot.
- `caddy.service` — HTTP reverse proxy, enabled at boot.

Both are detected as `running` with no drift from defined state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. |
| **FTL** | Forked The Daemon — Pi-hole's core DNS engine that replaces dnsmasq. |
| **PXE** | Preboot Execution Environment — protocol for booting machines over the network without a local OS. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to deliver boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; UEFI systems use `.efi` boot files. |
| **BIOS** | Basic Input/Output System — legacy firmware interface; uses `.kpxe` boot files. |
| **dnsmasq** | Lightweight DNS/DHCP server embedded inside Pi-hole for local records and DHCP. |
| **autossh** | Tool that maintains a persistent SSH tunnel, reconnecting automatically on failure. |
| **Caddy** | Web server / reverse proxy that routes HTTP traffic to internal services. |
| **Drift** | Difference between defined (intended) state and detected (actual) state on a node. |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning a null/blackhole address. |
| **MAC prefix** | First half of a MAC address (OUI) used to identify hardware vendors or device types. |
| **netboot.xyz** | Project providing network-bootable images for OS installation via PXE. |
| **OUI** | Organizationally Unique Identifier — vendor portion of a MAC address. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:53 AM EST.*
