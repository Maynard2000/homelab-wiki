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

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Pi clients get a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, authenticated as user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`
- Secrets loaded from `../vars/secrets.yml`

Playbook tasks in order:

1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Deploy dnsmasq drop-in files (notifies restart of `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Set up autossh tunnel and Caddy configuration

### Drift Detection

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected with no future additions planned. Both services are confirmed running on their expected ports. Drift status: **none**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **FTL** | Forked The Light — Pi-hole's core DNS engine that replaces dnsmasq. |
| **PXE** | Preboot eXecution Environment — protocol for booting machines over the network without a local OS. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to deliver boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; supports UEFI boot on x86_64. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot. |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **autossh** | A wrapper around SSH that automatically restarts tunnels if they drop. |
| **Tailscale** | A mesh VPN service providing private networking between devices. |
| **Drift** | Discrepancy between defined (intended) state and detected (actual) state of a node. |
| **dnsmasq** | Lightweight DNS/DHCP server; Pi-hole embeds it internally for DNS resolution. |
| **Caddy** | Web server acting as a reverse proxy, routing HTTP traffic to backend services. |
| **Sinkhole** | A DNS server that blocks requests to known ad/tracking domains by returning no answer. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:26 AM EST.*
