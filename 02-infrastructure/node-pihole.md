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

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Pi clients get a custom "Raspberry Pi Boot" prompt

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

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. Install required packages (autossh, docker, tailscale)
2. Enable `/etc/dnsmasq.d` loading via `pihole-FTL --config`
3. Set upstream DNS servers via CLI
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Configure autossh tunnel to `ai-master` on port 8090

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master.home`, allowing local access to the AI interface through the Pi-hole node.

### Drift Monitoring

The `profile_infra.yaml` tracks three states — `defined` (operator intent), `detected` (observed reality), and `future` (planned). For `pihole`, all three align at `active` with zero drift. No models are loaded on this node (`loaded_models: []`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses |
| **FTL** | Faster Than Light — Pi-hole's core DNS engine (the daemon that replaces dnsmasq) |
| **PXE** | Preboot eXecution Environment — protocol for booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE for boot images |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS in system boot |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `pihole.home`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS (used by Caddy) |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **Sinkhole** | Network technique of redirecting unwanted traffic (ads/trackers) to a dead end |
| **Reverse Proxy** | Server that forwards client requests to backend services, hiding them from the internet |
| **dnsmasq** | Lightweight DNS/DHCP server that Pi-hole embeds internally |
| **autossh** | Wrapper around SSH that automatically reconnects if the tunnel drops |
| **netboot.xyz** | Project providing network-bootable OS installers via PXE |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:22 AM EST.*
