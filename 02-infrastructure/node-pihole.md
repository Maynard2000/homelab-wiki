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

- Matches BIOS (`client-arch 0`), EFI x86-64 (`client-arch 7,9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The [Ansible](/glossary#ansible) playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infrastructure dir |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | PXE boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (tunnel to `ai-master`) | active |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`
6. **Set up autossh tunnel** — persistent tunnel on port 8090 to Raphael web runner on `ai-master`

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |
| `family_apps_ip` | `family-apps.home` |

### Drift Status

All defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are detected and running. No future roles are planned. The node is fully aligned with its declared intent — no drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses |
| **PXE** | Preboot Execution Environment — protocol for booting machines over the network without a local OS |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine (replaces legacy dnsmasq-only mode) |
| **dnsmasq** | Lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used during PXE boot to deliver boot images |
| **UEFI/EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; supports larger drives and secure boot |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC hardware initialization |
| **autossh** | Wrapper around SSH that automatically reconnects if the tunnel drops |
| **Caddy** | Web server with automatic HTTPS; used here as a reverse proxy |
| **Drift** | Discrepancy between declared intent (`defined`) and observed reality (`detected`) |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning a null/private address |
| **MAC prefix** | First half of a MAC address identifying the hardware manufacturer (used to detect Pi devices) |
| **netboot.xyz** | Project providing universal network boot menus for bare-metal provisioning |
| **Mesh VPN** | Peer-to-peer encrypted network overlay (e.g., Tailscale) allowing direct node communication |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:07 AM EST.*
