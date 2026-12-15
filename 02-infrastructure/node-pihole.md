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

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot.xyz boot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.

**`05-raphael-dns.conf`** — Explicit DNS pin:

- Forces `raphael.home` to resolve to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP/PXE boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled |
| `caddy` | 80 | `caddy.service` | enabled |
| `autossh` (tunnel) | 8090 | systemd unit | enabled |

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership.

The playbook references `../vars/secrets.yml` for sensitive variables and uses `pihole_ip: "192.168.1.2"` as the canonical address.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, authenticated as user `maynard`. This provides the homelab's AI interface with a stable entry point through the DNS gateway.

### Drift Monitoring

The `profile_infra.yaml` tracks three states:

- **Defined:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future:** none planned

All three roles are defined and detected with no drift. Both services (`pihole-FTL`, `caddy`) are confirmed running on their expected ports.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine that replaces dnsmasq in v5+ |
| **PXE** | Preboot Execution Environment — protocol for booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE for boot images |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS in system boot |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **FQDN** | Fully Qualified Domain Name — complete domain name including top-level domain |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **autossh** | Auto-restarting SSH — wrapper that maintains persistent SSH tunnels |
| **Tailscale** | WireGuard-based mesh VPN for private networking between devices |
| **drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **sinkhole** | DNS technique that blocks requests by returning a null/blackhole response |
| **reverse proxy** | Server that forwards client requests to appropriate backend services |
| **dnsmasq** | Lightweight DNS/DHCP server — embedded within Pi-hole for local resolution |
| **netboot.xyz** | Project providing network-bootable OS installers via PXE |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:31 AM EST.*
