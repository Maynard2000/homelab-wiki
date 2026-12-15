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

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- RPi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` and subdirectories (`/opt/infra/caddy`, `/opt/infra/caddy/data`) exist, owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`
- `pihole_upstreams`: `["1.1.1.1", "1.0.0.1"]`

The playbook loads secrets from `../vars/secrets.yml` and performs these operations in order:

1. Install required packages via `apt`.
2. Enable Pi-hole v6 dnsmasq.d loading.
3. Configure upstream DNS servers.
4. Deploy custom dnsmasq drop-in files (notifies handler to restart `pihole-FTL`).
5. Ensure `/opt/infra` directory structure.
6. Configure autossh tunnel to `ai-master` on port 8090.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master.home`, enabling access to the AI/RAG interface through the local network.

### Drift Monitoring

The node's status is tracked across three dimensions:

- **Defined:** `active` (operator intent)
- **Detected:** `active` (machine-observed)
- **Future:** `active` (planned state)

Drift is **none** — all three align. No models are loaded on this node (`loaded_models: []`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Forked The Daemon — Pi-hole's core DNS engine, a single binary handling DNS, DHCP, and TFTP. |
| **PXE** | Preboot Execution Environment — protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used during PXE boot to deliver boot images. |
| **dnsmasq** | Lightweight DNS/DHCP server embedded within Pi-hole; extended here via drop-in configs in `/etc/dnsmasq.d/`. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; EFI clients use `.efi` boot files. |
| **BIOS** | Basic Input/Output System — legacy firmware interface; BIOS clients use `.kpxe` boot files. |
| **autossh** | Tool that maintains a persistent SSH tunnel, automatically reconnecting if the connection drops. |
| **Caddy** | Web server acting as a reverse proxy, routing HTTP traffic on port 80 to appropriate backend services. |
| **Drift** | Discrepancy between defined (intended) state and detected (actual) state of a node. |
| **Sinkhole** | DNS technique where blocked domains resolve to a non-routable address, preventing ad/malware connections. |
| **netboot.xyz** | Project providing network-bootable images for multiple OS installers via PXE. |
| **Tailscale** | Zero-config VPN mesh networking tool installed on this node for secure remote access. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:55 PM EST.*
