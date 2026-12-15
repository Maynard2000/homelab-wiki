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

- Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- RPi clients receive a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Under `/opt/infra/`, owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/pxe/` — PXE boot files served via TFTP

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and performs:

1. **Package installation** — apt with cache refresh.
2. **Pi-hole v6 config** — enables `/etc/dnsmasq.d` loading, sets upstream DNS via `pihole-FTL --config`.
3. **dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`.
4. **Directory scaffolding** — ensures `/opt/infra` tree exists with correct ownership.
5. **Autossh tunnel** — maintains a persistent SSH tunnel named `raphael-tunnel` forwarding port 8090 to `ai-master.home` for the Raphael web runner.

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |
| `tunnel_port` | `8090` |

### Drift Monitoring

The profile tracks defined vs. detected state. All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected. Both services are defined as enabled and detected as running. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Faster Than Light — the core daemon of Pi-hole that handles DNS query processing and blocking. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current PCs for booting. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC boot (client-arch 0). |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole embeds internally for local DNS resolution and DHCP services. |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service. |
| **autossh** | A program that wraps SSH to automatically reconnect tunnels if they drop — used here for the Raphael tunnel. |
| **Drift** | The difference between what's declared (intent) and what's actually running (reality). Zero drift means perfect alignment. |
| **Sinkhole** | In networking, a server that "absorbs" unwanted traffic (ads/trackers) by returning a null or blocked response. |
| **MAC prefix** | The first half of a MAC address (hardware address), used here to identify Raspberry Pi devices by manufacturer. |
| **netboot.xyz** | A universal network boot menu that lets you choose which OS to install over the network. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:58 AM EST.*
