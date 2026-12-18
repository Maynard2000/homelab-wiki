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

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`
- Raspberry Pis are excluded from netboot.xyz (`tag:!rpi`)

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `tunnel_user` | `maynard` |
| `ai_master_ip` | `ai-master.home` |
| `family_apps_ip` | `family-apps.home` |

Secrets are loaded from `../vars/secrets.yml`.

### Playbook Task Flow

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, providing access to the AI/RAG interface through the pihole node.

### Network Role

As the DNS sinkhole, all lab clients point to `192.168.1.2` for name resolution. Caddy on port 80 provides HTTP reverse-proxy routing for services that resolve to this node via the local DNS records.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering, DHCP, and TFTP |
| **PXE** | Preboot Execution Environment — protocol for booting a machine over the network without a local OS |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to deliver boot images |
| **dnsmasq** | Lightweight DNS/DHCP server embedded inside Pi-hole; drop-in configs in `/etc/dnsmasq.d/` extend its behavior |
| **autossh** | Tool that maintains a persistent SSH tunnel, automatically reconnecting if the connection drops |
| **Caddy** | Web server / reverse proxy that routes HTTP traffic to backend services |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; `client-arch 7` and `9` identify EFI boot requests |
| **BIOS** | Basic Input/Output System — legacy firmware interface; `client-arch 0` identifies BIOS boot requests |
| **netboot.xyz** | Project providing network-bootable images for multiple OSes via PXE |
| **MAC prefix** | First half of a MAC address (e.g., `dc:a6:32`) used to identify device type (here, Raspberry Pi models) |
| **Drift** | Discrepancy between defined (intended) state and detected (actual) state in the homelab IaC model |
| **Sinkhole** | A DNS server that blocks or redirects unwanted domains (ads, trackers) rather than resolving them |
| **systemd unit** | A service managed by systemd; `pihole-FTL.service` and `caddy.service` run as enabled units |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:40 PM EST.*
