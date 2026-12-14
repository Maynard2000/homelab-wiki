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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients via `dhcp-match`.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` to BIOS clients and `netboot.xyz.efi` to EFI clients, excluding Raspberry Pis (which get their own boot path).

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/`.

### Directory Structure

The playbook provisions `/opt/infra/` with subdirectories owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy` | Caddy binary/config root |
| `/opt/infra/caddy/data` | Caddy data store |
| `/opt/infra/caddy/config` | Caddy configuration |
| `/opt/infra/pxe` | PXE boot files (TFTP root) |

### Installed Packages

The Ansible playbook ensures these are present: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks in execution order:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with JSON array.
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
6. **Provision directories** — creates `/opt/infra/` tree with correct ownership.

### Autossh Tunnel

A tunnel named `raphael-tunnel` is configured to forward port **8090** to the Raphael web runner on `ai-master`. This uses `autossh` for persistent connection maintenance, allowing the pihole node to proxy requests to the AI inference endpoint.

### Drift Detection

The profile declares `drift: none` — all defined services (`pihole-FTL`, `caddy`) are detected as running on their expected ports. No future services are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core daemon of Pi-hole that handles DNS filtering, query logging, and DHCP. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **Caddy** | A web server focused on automatic HTTPS and simple configuration, used here as a reverse proxy. |
| **autossh** | A program that launches SSH connections and automatically restarts them if they drop — used for persistent tunnels. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI x86_64 clients use arch codes 7 and 9. |
| **BIOS** | Basic Input/Output System — legacy firmware interface; PXE clients using BIOS have arch code 0. |
| **MAC prefix** | The first half of a MAC address (e.g., `dc:a6:32`) used to identify hardware vendors — here used to detect Raspberry Pi devices. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) in the homelab's state management. |
| **Sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, effectively "swallowing" unwanted traffic. |
| **Reverse proxy** | A server that forwards client requests to backend services, acting as a single entry point. |
| **Tailscale** | A mesh VPN service providing private networking between devices without open ports. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:08 AM EST.*
