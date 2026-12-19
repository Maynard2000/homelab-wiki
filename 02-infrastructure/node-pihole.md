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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE/TFTP boot server config |
| `05-raphael-dns.conf` | Explicit Raphael DNS record |

The PXE config (`02-pxe.conf`) handles:

- **Client architecture detection:** BIOS (arch 0), EFI x86_64 (arch 7/9)
- **Raspberry Pi MAC matching:** prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`
- **TFTP root:** `/opt/infra/pxe`
- **Boot files:** `netboot.xyz.kpxe` (BIOS), `netboot.xyz.efi` (EFI)
- **Raspberry Pi exclusion:** PXE boot tags exclude `tag:!rpi` devices

### Services

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE (`/opt/infra/pxe`), owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is configured via `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`.

**Key tasks in order:**

1. Install required packages (autossh, docker, tailscale)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Ensure `/opt/infra` directory structure
6. Deploy autossh tunnel configuration

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master.home`, using user `maynard`.

### Ports Summary

| Port | Service | Notes |
|------|---------|-------|
| 53 | Pi-hole FTL (DNS) | Primary lab DNS |
| 80 | Caddy (HTTP) | Reverse proxy |
| 8090 | autossh tunnel | Raphael web runner |
| 69 | TFTP | PXE boot (dnsmasq) |

### Drift Monitoring

The node's status is tracked across three dimensions:

- **Defined:** `active` (operator intent)
- **Detected:** `active` (machine-observed)
- **Future:** `active` (planned state)
- **Drift:** `none`

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected, with no future additions planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot Execution Environment — boots machines over network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to network clients |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware network address |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **autossh** | Auto-restarting SSH — maintains persistent tunnels |
| **TTL** | Time To Live — DNS cache duration or packet hop limit |
| **TLA** | Three-Letter Acronym |
| **FQDN** | Fully Qualified Domain Name — complete domain like `pihole.home` |
| **drift** | Mismatch between defined intent and detected reality |
| **sinkhole** | DNS blackhole — blocks unwanted domains by returning no address |
| **reverse proxy** | Server that forwards requests to backend services |
| **dnsmasq** | Lightweight DNS/DHCP server embedded in Pi-hole |
| **drop-in** | Additional config file loaded by a service at startup |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:25 AM EST.*
