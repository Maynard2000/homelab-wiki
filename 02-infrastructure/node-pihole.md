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

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`).
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients.

**`05-raphael-dns.conf`** — Explicit address mapping:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
├── pxe/
```

Owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master.home`, authenticated as user `maynard`.

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`)
2. Enable dnsmasq.d loading via `pihole-FTL --config misc.etc_dnsmasq_d true`
3. Set upstream DNS via `pihole-FTL --config dns.upstreams`
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Configure autossh tunnel

Variables are sourced from `../vars/secrets.yml` and inline playbook vars. The playbook uses `check_mode: false` for Pi-hole CLI commands to ensure idempotent execution.

### Drift Monitoring

The `profile_infra.yaml` tracks three states — `defined` (operator intent), `detected` (observed reality), and `future` (planned). For `pihole`, all three align at `active` with **zero drift**. No future roles or services are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **FTL** | Forked The Lightning — Pi-hole's core DNS engine (replaces legacy dnsmasq-only mode). |
| **PXE** | Preboot Execution Environment — protocol for booting machines over the network without a local OS. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to deliver boot images. |
| **UEFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; supports larger drives and faster boot. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC hardware initialization. |
| **MAC** | Media Access Control — unique hardware identifier assigned to network interfaces. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **autossh** | A wrapper around SSH that automatically restarts tunnels if they drop. |
| **Tailscale** | A mesh VPN that provides private networking between devices without port forwarding. |
| **Drift** | Discrepancy between declared intent (`defined`) and observed state (`detected`). |
| **Caddy** | A web server / reverse proxy that handles HTTP routing and TLS automatically. |
| **Sinkhole** | A DNS server that blocks queries to known ad/tracking domains, returning no answer. |
| **Drop-in config** | A small config file placed in a directory that a service reads in addition to its main config. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:53 PM EST.*
