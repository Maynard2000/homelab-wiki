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

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86-64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- RPi clients get a dedicated "Raspberry Pi Boot" PXE prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE (`/opt/infra/pxe`).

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
5. **Create directory structure** — `/opt/infra/` tree
6. **Autossh tunnel** — `raphael-tunnel` on port 8090 to `ai-master`

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, using user `maynard`. This provides the homelab access to the AI/RAG interface without exposing it directly.

### Node Registration

The node is `registered: true` in the IaC inventory with all three roles both defined and detected — no drift, no future work planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core engine handling DNS, DHCP, and blocking |
| **PXE** | Preboot Execution Environment — protocol for booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE for boot images |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS in UEFI boot |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `pihole.home`) |
| **IaC** | Infrastructure as Code — managing systems through declarative, versioned configs |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **autossh** | Auto-resurrecting SSH — wrapper that restarts SSH tunnels if they drop |
| **Tailscale** | WireGuard-based mesh VPN for private networking between devices |
| **Caddy** | Web server / reverse proxy with automatic HTTPS |
| **dnsmasq** | Lightweight DNS/DHCP server — embedded inside Pi-hole FTL |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **netboot.xyz** | Project providing network-bootable OS installers via PXE |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:55 PM EST.*
