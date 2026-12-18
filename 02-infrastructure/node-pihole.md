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

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7,9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Pi clients get a "Raspberry Pi Boot" prompt instead

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN for remote access

### Directory Structure

Created under `/opt/infra/` owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/pxe/` — TFTP root for PXE boot files

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |
| `autossh` (tunnel) | 8090 | — | active |

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra/` tree owned by `maynard`
6. **Configure autossh tunnel** — persistent tunnel to `ai-master` on port 8090 for Raphael web runner access

### Profile Registration

From `profile_infra.yaml`, the node is registered with:

- **Roles defined:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Roles detected:** all three confirmed running
- **Future roles:** none planned
- **Drift:** none — defined and detected states match exactly

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot eXecution Environment — boots machines over network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer for boot |
| **EFI** | Extensible Firmware Interface — modern BIOS replacement |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware network address |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **VPN** | Virtual Private Network — encrypted tunnel between networks |
| **TTL** | Time To Live — DNS cache duration or packet hop limit |
| **Drift** | Mismatch between defined intent and detected reality |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **Reverse Proxy** | Server that forwards requests to backend services |
| **dnsmasq** | Lightweight DNS/DHCP server embedded in Pi-hole |
| **autossh** | Wrapper around SSH that auto-reconnects dropped tunnels |
| **Caddy** | Web server known for automatic HTTPS and simple config |
| **IaC** | Infrastructure as Code — managing servers via declarative files |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:27 AM EST.*
