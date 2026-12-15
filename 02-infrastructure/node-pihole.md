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

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- RPi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit address mapping:

- `address=/raphael.home/192.168.1.2` — ensures Raphael resolves locally regardless of Pi-hole's blocklists.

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

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. It runs as user `maynard` and is managed via `autossh` for automatic reconnection.

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks in order:

1. **Install packages** — apt with cache refresh (3600s TTL).
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`.
6. **Configure Caddy** — deploy reverse proxy config.
7. **Set up autossh tunnel** — persistent tunnel to `ai-master:8090`.

### Node Profile Summary

| Field | Value |
|-------|-------|
| Registered | `true` |
| Roles (defined) | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Roles (detected) | All three match defined |
| Future roles | None planned |
| Drift | **none** |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. |
| **FTL** | Fast Telemetry Layer — the core daemon of Pi-hole that handles DNS filtering and query logging. |
| **PXE** | Preboot Execution Environment — protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to deliver boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; UEFI boots use `.efi` files. |
| **BIOS** | Basic Input/Output System — legacy firmware interface; BIOS boots use `.kpxe` files. |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **autossh** | A wrapper around SSH that automatically restarts the connection if it drops. |
| **dnsmasq** | Lightweight DNS/DHCP server; Pi-hole embeds it internally for DNS resolution. |
| **drop-in** | A small config file placed in a directory that extends a service's configuration without editing the main file. |
| **reverse proxy** | A server that forwards client requests to backend services, handling routing on a single port. |
| **sinkhole** | Deliberately blocking or redirecting unwanted traffic (ads, trackers) at the DNS level. |
| **drift** | Discrepancy between defined (desired) state and detected (actual) state in IaC. |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files. |
| **Tailscale** | A mesh VPN that provides private networking between devices without port forwarding. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:20 PM EST.*
