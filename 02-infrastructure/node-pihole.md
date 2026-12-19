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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Configs

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (arch 0), EFI x86_64 (arch 7/9) clients
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients

**`05-raphael-dns.conf`** — Explicit DNS override:
- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

Playbook creates under `/opt/infra/` (owned by `maynard`):

- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/pxe/` — PXE boot files

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. Key tasks:

1. Install required packages (autossh, docker, tailscale)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Deploy custom dnsmasq drop-in files (notifies restart of `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Set up autossh tunnel to `ai-master` on port 8090

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master.home`, allowing local access to the AI interface through the pihole node.

### Node Profile Summary

| Attribute | Value |
|-----------|-------|
| Registered | `true` |
| Roles (defined) | dns-sinkhole, reverse-proxy, pxe-boot-server |
| Roles (detected) | dns-sinkhole, reverse-proxy, pxe-boot-server |
| Drift | none |
| Loaded models | none |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telephony Accounting — the core engine of Pi-hole that handles DNS filtering and DHCP |
| **PXE** | Preboot eXecution Environment — protocol allowing machines to boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to deliver boot images |
| **UEFI/EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; UEFI boot files end in `.efi` |
| **BIOS** | Basic Input/Output System — legacy firmware interface; boot files end in `.kpxe` |
| **dnsmasq** | Lightweight DNS/DHCP server that Pi-hole uses internally for local DNS resolution |
| **drop-in config** | A small config file placed in a directory (like `/etc/dnsmasq.d/`) that extends the main service without editing its primary config |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops — used for persistent port forwarding |
| **reverse proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend |
| **Caddy** | A web server known for automatic HTTPS; here used as the homelab's reverse proxy |
| **sinkhole** | In DNS context, a server that blocks or redirects unwanted queries (ads, trackers) rather than resolving them |
| **drift** | The difference between declared intent (defined) and observed reality (detected) — `none` means they match |
| **Tailscale** | A mesh VPN service that creates a private network between devices without open ports |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:57 AM EST.*
