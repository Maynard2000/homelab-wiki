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

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE boot + TFTP serving |
| `05-raphael-dns.conf` | Explicit `raphael.home` address record |

The PXE config (`02-pxe.conf`) handles:

- **Client architecture matching:** BIOS (arch 0), EFI x86_64 (arch 7, 9)
- **Raspberry Pi MAC detection:** matches prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`
- **TFTP root:** `/opt/infra/pxe`
- **Boot logic:** non-RPi clients get `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI); RPi clients get a dedicated "Raspberry Pi Boot" prompt

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config/data |
| `/opt/infra/caddy/data` | `maynard` | Caddy persistent data |
| `/opt/infra/pxe` | root | TFTP boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`

Secrets are loaded from `../vars/secrets.yml`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, authenticated as user `maynard`.

### Node Registration

From `profile_infra.yaml`:

- **Registered:** `true`
- **Roles defined = detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future roles:** none planned
- **Drift:** `none` — all defined services are running as expected

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine (replaces legacy dnsmasq-only mode) |
| **PXE** | Preboot Execution Environment — network boot protocol for installing OS without physical media |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to load boot images |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; UEFI boot files end in `.efi` |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot |
| **dnsmasq** | Lightweight DNS/DHCP server; Pi-hole embeds it internally |
| **drop-in** | A config snippet placed in a directory that the main service auto-loads |
| **autossh** | Tool that maintains a persistent SSH tunnel, reconnecting automatically |
| **Caddy** | Web server / reverse proxy that handles HTTP routing and TLS |
| **netboot.xyz** | Project providing universal network boot menus for bare-metal provisioning |
| **drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **sinkhole** | DNS technique that blocks unwanted domains by returning a null/blackhole response |
| **RAG** | Retrieval-Augmented Generation — AI pattern combining search with language models |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:22 AM EST.*
