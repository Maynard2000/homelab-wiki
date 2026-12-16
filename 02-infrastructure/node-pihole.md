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

### dnsmasq Drop-in Configs

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7,9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- Pi clients get a "Raspberry Pi Boot" prompt instead

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | PXE/TFTP boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. It runs as user `maynard` and uses `autossh` for automatic reconnection.

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. Install packages (autossh, docker, tailscale)
2. Enable dnsmasq.d loading in Pi-hole v6
3. Configure upstream DNS servers
4. Deploy dnsmasq drop-in configs (notifies handler to restart `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Set up autossh tunnel

Variables are sourced from `../vars/secrets.yml` and inline playbook vars. The playbook uses `pihole_ip: "192.168.1.2"` as the canonical address.

### Drift Detection

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected with no drift. No future roles are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot eXecution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **UEFI** | Unified Extensible Firmware Interface — modern BIOS replacement |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `wiki.home`) |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **autossh** | Auto-restarting SSH — maintains persistent tunnels through failures |
| **drift** | Mismatch between defined intent and detected reality |
| **sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **reverse proxy** | Server that forwards requests to appropriate backend services |
| **dnsmasq** | Lightweight DNS/DHCP server embedded within Pi-hole |
| **drop-in config** | Additional config file loaded by a service from a designated directory |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:04 AM EST.*
