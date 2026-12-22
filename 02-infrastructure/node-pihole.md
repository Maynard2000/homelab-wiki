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
- **dnsmasq drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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

### dnsmasq Drop-in Files

Pi-hole v6's built-in dnsmasq is extended via drop-in configs in `/etc/dnsmasq.d/`. The Ansible playbook (`pihole.yml`) deploys two files:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7,9`), and Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`, excluding Raspberry Pi devices.
- Logs [DHCP](/glossary#dhcp) activity.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/` | Base infrastructure directory |
| `/opt/infra/caddy/` | Caddy config and data |
| `/opt/infra/caddy/data` | Caddy runtime data |
| `/opt/infra/pxe` | PXE boot file root (TFTP) |

### Services

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

All configuration is managed via `pihole.yml`, targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — `apt` with cache refresh (3600s TTL).
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true` (required for Pi-hole v6 to read `/etc/dnsmasq.d/`).
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — ensures `/opt/infra/` tree exists with correct ownership.

### Port Summary

| Port | Protocol | Service |
|------|----------|---------|
| 53 | TCP/UDP | Pi-hole FTL (DNS) |
| 80 | TCP | Caddy (HTTP) |
| 8090 | TCP | Autossh tunnel → ai-master |
| 69 | UDP | TFTP (PXE boot) |

### Systemd Units

Both core services run as systemd units set to `enabled`:

- `pihole-FTL.service` — DNS resolution and ad-blocking
- `caddy.service` — HTTP reverse proxy

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined, detected, and active. No future roles are planned. Drift is **none** — the declared state in `profile_infra.yaml` matches observed reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from a network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **FTL** | FTLDNS — Pi-hole's core DNS engine, a fork of dnsmasq with added gravity-list blocking. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it for DNS resolution. |
| **drop-in** | A configuration snippet placed in a directory (e.g., `/etc/dnsmasq.d/`) that is automatically loaded alongside the main config. |
| **autossh** | A program that monitors and automatically restarts SSH tunnels if they drop. |
| **reverse proxy** | A server that forwards client requests to appropriate backend servers, often handling TLS termination and routing. |
| **sinkhole** | In DNS context, redirecting blocked domains to a non-routable address to prevent ad/malware connections. |
| **systemd** | The init system and service manager on modern Linux; manages unit files that define how services start/stop. |
| **drift** | The difference between declared (desired) state and detected (actual) state in infrastructure-as-code. |
| **netboot.xyz** | A PXE boot menu providing network-based OS installation options. |
| **Tailscale** | A mesh VPN service providing secure private networking between devices. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:04 PM EST.*
