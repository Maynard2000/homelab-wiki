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

- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` for BIOS and `netboot.xyz.efi` for EFI clients (excluding RPi devices).

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` with subdirectories for `caddy`, `caddy/data`, and `caddy/config`, all owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled |
| `caddy` | 80 | `caddy.service` | enabled |

Both services are detected as running with no drift between defined and detected state.

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling local access to the AI/RAG interface through the Pi-hole node.

### PXE Boot Flow

1. Client broadcasts DHCP request.
2. Pi-hole's dnsmasq matches client architecture and tags accordingly.
3. Non-RPi clients receive `netboot.xyz` boot image via TFTP from `/opt/infra/pxe`.
4. Raspberry Pi devices are identified but excluded from netboot.xyz (handled separately).

### Role Alignment

| State | Roles |
|-------|-------|
| Defined | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Detected | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Future | *(none)* |

No drift exists — all defined roles are confirmed running.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses that machines use to connect. |
| **FTL** | Forked The Lighttpd — the core daemon of Pi-hole that handles DNS query filtering, blocking, and forwarding. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk, useful for installing OSes on bare metal. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images (no authentication, no complexity). |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server that Pi-hole embeds internally; drop-in configs in `/etc/dnsmasq.d/` extend its behavior. |
| **autossh** | A program that wraps SSH to automatically reconnect tunnels if they drop — used here to maintain a persistent port forward. |
| **Caddy** | A web server that acts as a reverse proxy, routing incoming HTTP requests to the correct backend service based on hostname. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI x86_64 refers to 64-bit UEFI-booted machines. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network; dnsmasq handles this alongside DNS. |
| **Drift** | A mismatch between what's *defined* (intended configuration) and what's *detected* (actual running state); `none` means everything matches. |
| **Sinkhole** | In networking, a sinkhole "absorbs" traffic — here, Pi-hole sinks ad/tracker DNS queries so they never reach the client. |
| **Reverse Proxy** | A server that sits in front of other services, receiving client requests and forwarding them to the appropriate backend — clients only see the proxy. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:05 AM EST.*
