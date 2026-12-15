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

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86-64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Pi clients get a "Raspberry Pi Boot" prompt instead

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Created under `/opt/infra/` owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/pxe/` — PXE boot files served via TFTP

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |
| `autossh` | 8090 | (tunnel) | to `ai-master` |

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. Install packages (`apt`)
2. Enable dnsmasq.d loading (`pihole-FTL --config misc.etc_dnsmasq_d true`)
3. Set upstream DNS (`pihole-FTL --config dns.upstreams`)
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Configure autossh tunnel to `ai-master` on port 8090

### Profile Registration

From `profile_infra.yaml`, the node is `registered: true` with all three roles both defined and detected — no drift. No future roles are planned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Faster Than Light — the core daemon of Pi-hole that handles DNS resolution and ad-blocking |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI systems to boot |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally for local name resolution |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **autossh** | A program that maintains a persistent SSH tunnel, automatically reconnecting if the connection drops |
| **Tailscale** | A mesh VPN service that creates a private network between devices without port forwarding |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what's actually running (`detected`) |
| **Sinkhole** | A DNS technique where blocked domains resolve to nothing (or a null address), preventing ad/tracker connections |
| **netboot.xyz** | A project providing network-bootable menus for installing various operating systems |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:14 AM EST.*
