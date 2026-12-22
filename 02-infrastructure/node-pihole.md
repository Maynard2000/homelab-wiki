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
- **dnsmasq drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](#learning-corner) boot and custom DNS records.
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

Pi-hole v6's built-in dnsmasq is extended via drop-in configs in `/etc/dnsmasq.d/`. The Ansible playbook deploys two files:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`), EFI x86-64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

| Path | Purpose |
|------|---------|
| `/opt/infra` | Base infrastructure directory |
| `/opt/infra/caddy` | Caddy config & data |
| `/opt/infra/caddy/data` | Caddy persistent data |
| `/opt/infra/pxe` | TFTP root for PXE boot |

All owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership
6. **Autossh tunnel** — maintains SSH tunnel to `ai-master` on port 8090 (Raphael web runner)

### Autossh Tunnel

| Parameter | Value |
|-----------|-------|
| Name | `raphael-tunnel` |
| Target | `ai-master.home` |
| Local port | 8090 |
| User | `maynard` |

### Drift Detection

The `profile_infra.yaml` tracks three states:

- **Defined:** operator-authored intent (roles, services)
- **Detected:** machine-observed reality (running services)
- **Future:** planned work (currently empty for this node)

All three align — `drift: none`. No future roles or services are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **PXE** | Preboot Execution Environment — network boot protocol for OS provisioning |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine (replaces legacy dnsmasq-only mode) |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot files |
| **UEFI/EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **RAG** | Retrieval-Augmented Generation — AI technique combining search with LLM output |
| **Drift** | Discrepancy between defined intent and detected reality |
| **Drop-in** | A config snippet loaded by a parent service (here, dnsmasq configs loaded by Pi-hole) |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no/invalid response |
| **Reverse Proxy** | Server that forwards requests to backend services (here, Caddy routes HTTP) |
| **Autossh** | Wrapper around SSH that automatically reconnects if the tunnel drops |
| **Tailscale** | Zero-config VPN mesh using WireGuard for secure node-to-node connectivity |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:37 PM EST.*
