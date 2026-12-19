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

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (arch 0), EFI x86_64 (arch 7/9) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
└── pxe/
```

Owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. Install packages (`apt`).
2. Enable dnsmasq.d loading in Pi-hole v6.
3. Set upstream DNS servers.
4. Deploy dnsmasq drop-in configs (notifies handler to restart `pihole-FTL`).
5. Create `/opt/infra` directory structure.

Variables are sourced from `../vars/secrets.yml`. Key playbook vars:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling local access to the AI interface.

### Drift Monitoring

The profile tracks defined vs. detected state. Currently both roles and services match perfectly — no drift present.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine (replaces legacy dnsmasq-only mode) |
| **PXE** | Preboot eXecution Environment — protocol for booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE for boot images |
| **UEFI/EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **autossh** | A wrapper around SSH that automatically restarts tunnels if they drop |
| **reverse proxy** | A server that forwards client requests to backend services (here, Caddy routes HTTP) |
| **sinkhole** | A DNS server that blocks queries to known ad/malware domains |
| **drop-in config** | A small config file placed in a directory that extends a larger service's configuration |
| **drift** | Discrepancy between declared intent (defined) and observed reality (detected) |
| **systemd unit** | A service definition file managed by systemd (Linux init system) |
| **netboot.xyz** | A PXE boot menu offering network-installable OS images |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:43 AM EST.*
