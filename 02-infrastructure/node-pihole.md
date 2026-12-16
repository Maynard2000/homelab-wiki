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

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot types.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them separately.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
- Pi clients get a "Raspberry Pi Boot" prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN for remote access

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories for Caddy configuration (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE boot files (`/opt/infra/pxe`).

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with 3600s cache validity.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copies config files, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`.

The playbook references `../vars/secrets.yml` for sensitive variables and uses `pihole_ip: "192.168.1.2"` as the canonical address.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, enabling remote AI interface access through the pihole node.

### Drift Monitoring

The profile tracks three states — `defined` (operator intent), `detected` (machine reality), and `future` (planned work). All three align at `active` with zero drift, confirming the node matches its declared specification exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **FTL** | Fork The Lightning — Pi-hole's core DNS engine, a single binary handling DNS, DHCP, and TFTP. |
| **PXE** | Preboot Execution Environment — protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used during PXE boot to deliver boot images. |
| **dnsmasq** | Lightweight DNS/DHCP server that Pi-hole embeds internally; extended here via drop-in configs. |
| **autossh** | Wrapper around SSH that automatically reconnects if the tunnel drops — used for persistent port forwarding. |
| **Caddy** | Web server acting as a reverse proxy, routing HTTP requests to appropriate backend services. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; EFI x86_64 refers to 64-bit UEFI boot. |
| **Tailscale** | Mesh VPN service providing secure peer-to-peer networking between nodes without open ports. |
| **Drift** | Discrepancy between declared configuration (`defined`) and observed reality (`detected`); zero drift means perfect alignment. |
| **Sinkhole** | DNS technique where blocked domains resolve to a null address, preventing ad/malware connections. |
| **netboot.xyz** | Project providing universal network boot menus supporting multiple OS installers via PXE. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:48 AM EST.*
