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

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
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
| `/opt/infra` | `maynard` | Base infrastructure dir |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP/PXE boot files |

### Autossh Tunnel

A persistent SSH tunnel (`raphael-tunnel`) forwards port **8090** to the Raphael web runner on `ai-master`, authenticated as user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |
| `autossh` | 8090 | (tunnel) | running |

### Ansible Playbook

The node is provisioned via `pihole.yml`:

- **Hosts:** `pihole`
- **Become:** `true` (root)
- **Vars file:** `../vars/secrets.yml`
- **Key tasks:**
  1. Install packages (autossh, docker, tailscale)
  2. Enable `/etc/dnsmasq.d` loading in Pi-hole v6
  3. Configure upstream DNS servers via CLI
  4. Deploy dnsmasq drop-in configs (notifies handler to restart `pihole-FTL`)
  5. Create `/opt/infra` directory structure
  6. Set up autossh tunnel to `ai-master`

### Network Role

The node sits at the network edge as the default DNS resolver. All `.home` domain queries across the lab resolve through this node. Caddy fronts HTTP traffic, routing requests to backend services by hostname. The PXE/TFTP subsystem enables network booting of new bare-metal nodes using netboot.xyz images.

### Drift Monitoring

Per `profile_infra.yaml`, the node's status is tracked across three dimensions:

- **Defined:** `active` (operator intent)
- **Detected:** `active` (machine-observed)
- **Future:** `active` (planned state)
- **Drift:** `none`

No roles, services, or configurations are planned for addition (`future: []`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering and query logging |
| **PXE** | Preboot Execution Environment — protocol allowing computers to boot from a network instead of local storage |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer protocol used by PXE to deliver boot images |
| **UEFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; the boot standard on most current hardware |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization before OS boot |
| **dnsmasq** | Lightweight DNS/DHCP server that Pi-hole uses internally for DNS resolution and DHCP services |
| **autossh** | Wrapper around SSH that automatically reconnects if the tunnel drops — used for persistent port forwarding |
| **Caddy** | Web server and reverse proxy that routes incoming HTTP requests to the correct backend service |
| **sinkhole** | In networking, a DNS sinkhole intercepts and blocks requests to known ad/tracker domains |
| **drift** | Discrepancy between declared configuration (defined) and actual running state (detected) |
| **FQDN** | Fully Qualified Domain Name — complete domain name including all labels (e.g., `pihole.home`) |
| **MAC prefix** | First half of a MAC address that identifies the hardware manufacturer — used here to detect Raspberry Pi devices |
| **netboot.xyz** | Project providing network-bootable images for multiple OSes via PXE |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:17 AM EST.*
