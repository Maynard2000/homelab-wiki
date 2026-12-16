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

### dnsmasq Drop-in Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- Provides a "Raspberry Pi Boot" PXE prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook (`pihole.yml`) installs:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN for remote access

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories for Caddy configuration (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE boot files (`/opt/infra/pxe`).

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling local access to the AI/RAG interface.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`.

The playbook references `../vars/secrets.yml` for sensitive variables and uses inventory variables (`pihole_ip`, `ai_master_ip`, `tunnel_user`).

### Drift Monitoring

The `profile_infra.yaml` tracks defined vs. detected state. For `pihole`, all three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) and both services are confirmed running with **zero drift**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handling — the core engine of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI systems to boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC booting. |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine. |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops — ideal for persistent port forwarding. |
| **Tailscale** | A mesh VPN that creates a private encrypted network between devices without complex firewall rules. |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole embeds it internally and extends it via drop-in config files. |
| **Drift** | The difference between what's *defined* (intended config) and what's *detected* (actual running state). Zero drift means perfect alignment. |
| **Sinkhole** | In networking, a "sinkhole" redirects unwanted traffic (ads, trackers) into a black hole — i.e., blocks it. |
| **Reverse Proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend. |
| **Raspberry Pi** | A small, low-cost single-board computer popular for homelab projects and PXE boot targets. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:34 PM EST.*
