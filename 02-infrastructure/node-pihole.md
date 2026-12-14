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
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
- Raspberry Pi clients get a dedicated "Raspberry Pi Boot" PXE prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Directory Structure

The playbook ensures the following layout under `/opt/infra`:

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base directory |
| `/opt/infra/caddy` | `maynard` | Caddy root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/caddy/config` | `maynard` | Caddy config |
| `/opt/infra/pxe` | `maynard` | PXE/TFTP root |

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel (`raphael-tunnel`) forwards port **8090** to the Raphael web runner on `ai-master`. This is managed via `autossh` under the `maynard` user account.

### Ansible Playbook

The node is provisioned by `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key task sequence:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts`.
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
6. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership.

Variables are sourced from `../vars/secrets.yml` and inline playbook vars. The playbook uses `check_mode: false` on Pi-hole CLI commands to ensure idempotent configuration regardless of dry-run state.

### Drift Monitoring

The `profile_infra.yaml` tracks three states — `defined` (operator intent), `detected` (machine reality), and `future` (planned). For `pihole`, all three report `active` with **zero drift**, confirming the node matches its declared specification exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Forked The Lighttpd — the core daemon of Pi-hole that handles DNS query processing, blocking, and logging. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used for booting on UEFI-capable hardware. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization and booting. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server that Pi-hole uses internally for DNS resolution and local record serving. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — used for persistent tunnels. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name specifying a host (e.g., `pihole.home`). |
| **Drift** | The difference between declared configuration (intent) and observed reality (detected state). Zero drift means the node matches its spec. |
| **Sinkhole** | In networking, a technique where DNS queries for unwanted domains are redirected to a non-routable address, effectively blocking access. |
| **Reverse Proxy** | A server that sits in front of other servers, forwarding client requests to the appropriate backend — here, Caddy routes HTTP traffic. |
| **MAC Prefix** | The first half of a MAC address, identifying the hardware manufacturer — used here to detect Raspberry Pi devices. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:10 AM EST.*
