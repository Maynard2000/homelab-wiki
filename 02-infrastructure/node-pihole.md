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

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- RPi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Forces `raphael.home` to resolve to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook provisions `/opt/infra/` with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE (`/opt/infra/pxe`), owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and performs:

1. **Package installation** — apt with cache refresh.
2. **Pi-hole v6 config** — enables `/etc/dnsmasq.d` loading, sets upstream DNS via `pihole-FTL --config`.
3. **dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`.
4. **Directory provisioning** — creates `/opt/infra` tree for Caddy and PXE.
5. **Autossh tunnel** — establishes persistent SSH tunnel to `ai-master` on port 8090 for Raphael web runner access.

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |
| `pihole_upstreams` | `1.1.1.1`, `1.0.0.1` |

### Drift Status

All three roles (defined, detected) match. No future roles planned. Drift is **none** — the node is fully converged with its declared intent.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering, query logging, and DHCP. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware interface on most current PCs. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC hardware initialization. |
| **MAC** | Media Access Control — a unique hardware identifier assigned to network interfaces (e.g., `dc:a6:32:...`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines. |
| **autossh** | A wrapper around SSH that automatically restarts the connection if it drops — ideal for persistent tunnels. |
| **Tunnel** | A network pathway through an encrypted connection, forwarding a remote port locally. |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole embeds it internally and supports drop-in configs in `/etc/dnsmasq.d/`. |
| **Caddy** | A web server that also functions as a reverse proxy, routing HTTP requests to backend services. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected) — zero drift means perfect alignment. |
| **Sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, effectively "swallowing" unwanted traffic. |
| **Upstream DNS** | The external DNS servers (here, Cloudflare) that Pi-hole forwards unresolved queries to. |
| **Raspberry Pi** | A low-cost single-board computer; identified here by MAC address prefixes for PXE boot differentiation. |
| **netboot.xyz** | A PXE boot menu that lets you choose from many OS installers and tools over the network. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:05 PM EST.*
