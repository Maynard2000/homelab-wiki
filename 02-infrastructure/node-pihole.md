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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-In Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- RPi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, authenticated as user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`
- Secrets loaded from `../vars/secrets.yml`

**Task flow:**

1. Install packages (`apt`).
2. Enable `/etc/dnsmasq.d` loading via `pihole-FTL --config`.
3. Set upstream DNS servers.
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`).
5. Create `/opt/infra` directory structure.
6. Configure Caddy, autossh tunnels, and supporting services.

### Drift Monitoring

The `profile_infra.yaml` tracks defined vs. detected state. For `pihole`, all three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected. Both services are confirmed running. Drift is **none**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Faster and Faster than Lightning — the core daemon of Pi-hole that handles DNS filtering |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot images |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI systems to boot |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs |
| **MAC** | Media Access Control — a unique hardware address assigned to every network interface |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine |
| **Autossh** | A wrapper around SSH that automatically reconnects if the connection drops — ideal for persistent tunnels |
| **Tunnel** | A port-forwarding pathway through an encrypted connection, making a remote service reachable locally |
| **Drift** | The difference between what is *defined* (intended config) and what is *detected* (actual running state) |
| **Sinkhole** | A DNS server that blocks (or "sinks") requests to known ad/tracker domains, preventing them from resolving |
| **Reverse Proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend |
| **Caddy** | A web server known for automatic HTTPS; here used as the homelab's reverse proxy |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally |
| **Drop-in config** | A small config file placed in a directory that the main service reads automatically at startup |
| **Netboot.xyz** | A project providing network-bootable menus for installing various operating systems |
| **Tailscale** | A mesh VPN service that creates private networks between devices without complex firewall rules |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:34 AM EST.*
