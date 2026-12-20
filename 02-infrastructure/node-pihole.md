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
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-In Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE/TFTP boot server config |
| `05-raphael-dns.conf` | Explicit Raphael DNS record |

**PXE boot (`02-pxe.conf`)** enables TFTP from `/opt/infra/pxe` and handles three client architectures:

- **BIOS** (client-arch 0) → `netboot.xyz.kpxe`
- **EFI x86_64** (client-arch 7, 9) → `netboot.xyz.efi`
- **Raspberry Pi** (MAC-based detection) → dedicated boot prompt

Raspberry Pi MAC prefixes detected: `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`.

### Reverse Proxy

Caddy runs as a systemd service on port 80, with its data directory at `/opt/infra/caddy/data`. It routes HTTP traffic to the appropriate backend services across the homelab.

### SSH Tunnel

An **autossh** tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, providing remote AI interface access through this gateway node.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (autossh) | active |

### Installed Packages

The Ansible playbook (`pihole.yml`) installs:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN connectivity

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
└── pxe/          # TFTP root for PXE boot
```

All directories are owned by user `maynard`.

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree with correct ownership
6. **Configure autossh tunnel** — port 8090 to `ai-master`

Secrets are loaded from `../vars/secrets.yml`.

### Node Profile Summary

| Attribute | Value |
|-----------|-------|
| Registered | `true` |
| Roles (defined) | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Roles (detected) | all three confirmed |
| Drift | **none** |
| Future roles | none planned |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Layer — the core engine of Pi-hole that handles DNS filtering and query resolution. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to deliver boot images. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC hardware initialization (client-arch 0). |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; supports UEFI boot on x86_64 systems. |
| **MAC** | Media Access Control — a unique hardware identifier assigned to network interfaces, used here for device classification. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **autossh** | A wrapper around SSH that automatically restarts the connection if it drops, ideal for persistent tunnels. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally to handle DNS resolution. |
| **drop-in config** | A small configuration file placed in a directory (like `/etc/dnsmasq.d/`) that extends or overrides a larger service's settings without modifying the main config. |
| **systemd** | The init system and service manager on modern Linux; manages startup, shutdown, and lifecycle of daemons via unit files. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node; zero drift means everything matches. |
| **sinkhole** | In networking, a sinkhole redirects unwanted traffic (ads, trackers) to a dead end, effectively blocking it. |
| **reverse proxy** | A server that sits in front of backend services

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:08 PM EST.*
