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
- **Caddy** handles [HTTP](/glossary#http) on port 80.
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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients via `dhcp-match`.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients; RPi clients get a dedicated boot prompt.

**`05-raphael-dns.conf`** — Explicit address record pinning `raphael.home` to `192.168.1.2`.

### Directory Structure

The playbook ensures the following layout under `/opt/infra/`:

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base directory |
| `/opt/infra/caddy` | `maynard` | Caddy root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/caddy/config` | `maynard` | Caddy config |
| `/opt/infra/pxe` | `maynard` | PXE boot files |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using the `maynard` user for SSH authentication.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key task flow:

1. **Install packages** — apt installs autossh, docker, tailscale.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with JSON array.
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
6. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership.
7. **Deploy autossh tunnel** — configures persistent [SSH](/glossary#ssh) tunnel for Raphael access.

Secrets are loaded from `../vars/secrets.yml` via `vars_files`.

### Drift Detection

The profile declares two services (`pihole-FTL`, `caddy`) and discovery confirms both running on their expected ports. No future services are planned. Drift status: **none** — intent matches reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handlers — the core daemon of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from a network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **Caddy** | A web server that functions as a reverse proxy, routing HTTP requests to backend services. |
| **autossh** | A program that periodically attempts to reconnect an SSH session if it drops, maintaining persistent tunnels. |
| **drift** | The difference between declared intent (defined) and observed reality (detected); "none" means they match. |
| **sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, effectively "swallowing" ad traffic. |
| **MAC prefix** | The first half of a MAC address (e.g., `dc:a6:32`), used here to identify Raspberry Pi hardware by manufacturer. |
| **netboot.xyz** | A project providing network-bootable images for multiple OSes, served here via PXE. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS, used by UEFI-booting systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC boot, identified by client-arch 0 in DHCP. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:41 PM EST.*
