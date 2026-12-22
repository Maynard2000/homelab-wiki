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
- **[dnsmasq](/glossary#dnsmasq) drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients

**`05-raphael-dns.conf`** — Explicit DNS override:

```
address=/raphael.home/192.168.1.2
```

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |

### SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`.

**Key tasks in order:**

1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`)
2. Enable Pi-hole v6 dnsmasq.d loading via CLI
3. Configure upstream DNS servers via CLI
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Deploy [Caddy](/glossary#caddy) configuration
7. Set up [autossh](/glossary#autossh) tunnel for Raphael web runner

### Drift Detection

The node's status is fully aligned:

- **Defined roles:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Detected roles:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **[Future](/glossary#future) roles:** none planned
- **[Drift](/glossary#drift):** none

All defined services (`pihole-FTL`, `caddy`) are detected as running on their expected ports. No configuration drift exists between intent and reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering and query logging |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot images |
| **UEFI / EFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; UEFI boots use `.efi` files |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs |
| **autossh** | A program that wraps SSH and automatically reconnects if the connection drops — ideal for persistent tunnels |
| **Caddy** | A web server that acts as a reverse proxy, forwarding HTTP requests to the correct backend service |
| **Drift** | A mismatch between what is *defined* (intended config) and what is *detected* (actual running state) |
| **Sinkhole** | In DNS context, a server that blocks or redirects unwanted queries (ads, trackers) rather than resolving them |
| **MAC prefix** | The first half of a MAC address (hardware address), used here to identify device types like Raspberry Pi |
| **Tailscale** | A mesh VPN service that creates private networks between devices without open ports |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:04 AM EST.*
