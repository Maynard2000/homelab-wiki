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
|------|---------|
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi devices
- Pi devices get a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled |
| `caddy` | 80 | `caddy.service` | enabled |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for `caddy` and `caddy/data`, owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is configured by `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`.

Key tasks in order:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`
5. **Ensure directory structure** — creates `/opt/infra` tree
6. **Restart pihole-FTL** — triggered by handler on dnsmasq config changes

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard` via `autossh`.

### Profile Registration

In `profile_infra.yaml`, the node is registered with:

- **Roles defined & detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future roles:** none
- **Drift:** none — all defined services are running as expected

### Network Position

The node sits at `192.168.1.2` and serves as the DNS resolver for all lab clients. Any device configured to use this IP as its DNS server will have ad-blocking, local DNS resolution, and PXE boot capabilities available transparently.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot Execution Environment — boots machines over network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer for boot |
| **EFI** | Extensible Firmware Interface — modern BIOS replacement |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware network address |
| **TTL** | Time To Live — DNS cache duration or packet hop limit |
| **TLA** | Three-Letter Acronym |
| **Drift** | Mismatch between defined intent and detected reality |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **Reverse Proxy** | Server that forwards requests to backend services |
| **Autossh** | Auto-restarting SSH tunnel for persistent port forwarding |
| **Drop-in** | Additional config file loaded by a service at startup |
| **Upstream DNS** | External DNS servers queried when local resolution fails |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:28 AM EST.*
