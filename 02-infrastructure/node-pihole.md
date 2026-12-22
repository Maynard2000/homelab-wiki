# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node (`192.168.1.2`) is the homelab's network infrastructure gateway, handling three critical roles:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a native service host with Docker available for auxiliary workloads. It acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

**Architecture at a glance:**

- **Pi-hole FTL** handles DNS on port 53 (systemd unit `pihole-FTL.service`).
- **Caddy** handles HTTP on port 80 (systemd unit `caddy.service`).
- **dnsmasq drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

### dnsmasq Drop-in Files

Pi-hole v6's built-in dnsmasq is extended via drop-in configs deployed to `/etc/dnsmasq.d/`. The Ansible playbook enables this path with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

Two drop-in files are managed:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`
- Raspberry Pis are excluded from netboot.xyz (`tag:!rpi`)

**`05-raphael-dns.conf`** — Custom DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP/PXE boot files |

### Services

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`.

**Key variables:**

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`

**Task flow:**

1. Install packages (apt)
2. Enable `/etc/dnsmasq.d` loading in Pi-hole v6
3. Configure upstream DNS servers
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Configure autossh tunnel to `ai-master` on port 8090

### Port Summary

| Port | Protocol | Service |
|------|----------|---------|
| 53 | TCP/UDP | Pi-hole FTL (DNS) |
| 80 | TCP | Caddy (HTTP) |
| 8090 | TCP | autossh → ai-master |
| 69 | UDP | TFTP (PXE boot) |

### Systemd Units

Both services are enabled at boot:

- `pihole-FTL.service` — DNS resolution and ad-blocking
- `caddy.service` — HTTP reverse proxy

### Drift Status

All defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are detected and running. No future roles are planned. Drift is **none**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine (replaces legacy dnsmasq-only mode) |
| **PXE** | Preboot eXecution Environment — network boot protocol for installing OS without local media |
| **TFTP** | Trivial File Transfer Protocol — simple UDP file transfer used by PXE clients |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS in system boot |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **autossh** | Auto-restarting SSH — wrapper that maintains persistent SSH tunnels |
| **TLD** | Top-Level Domain — the suffix of a domain (e.g., `.home`, `.dev`) |
| **drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **sinkhole** | DNS technique that blocks unwanted domains by returning a null/blackhole response |
| **reverse proxy** | Server that forwards requests to backend services, often handling TLS termination |
| **netboot.xyz** | Project providing unified network boot menu for multiple OS installers |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:00 PM EST.*
