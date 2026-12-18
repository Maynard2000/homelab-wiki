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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from x86 netboot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook ensures these are present: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories for `caddy`, `caddy/data`, and PXE boot assets.

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and performs:

1. Package installation (autossh, docker, tailscale).
2. Pi-hole v6 CLI configuration (upstreams, dnsmasq.d enablement).
3. Deployment of dnsmasq drop-in files with a handler to restart `pihole-FTL` on change.
4. Directory scaffolding under `/opt/infra/`.
5. Autossh tunnel setup for Raphael web runner access on port 8090.

### Key Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 53 | TCP/UDP | DNS (Pi-hole FTL) |
| 80 | TCP | HTTP (Caddy reverse proxy) |
| 8090 | TCP | Autossh tunnel → Raphael web runner |
| 69 | UDP | TFTP (PXE boot) |

### Systemd Units

Both core services run as systemd units:

- `pihole-FTL.service` — DNS resolution and ad-blocking.
- `caddy.service` — HTTP reverse proxy.

Both are set to `enabled` state, ensuring they start on boot.

### Drift Monitoring

The profile tracks three states — `defined` (operator intent), `detected` (observed reality), and `future` (planned work). All three align at `active` with no drift, meaning the node matches its declared configuration exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handling — the core engine of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot images. |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs in `/etc/dnsmasq.d/` extend its behavior. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; EFI clients use `.efi` boot files. |
| **BIOS** | Basic Input/Output System — legacy firmware interface; BIOS clients use `.kpxe` boot files. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — used here for persistent tunnels. |
| **Caddy** | A web server acting as a reverse proxy, routing HTTP requests to appropriate backend services. |
| **Drift** | The difference between declared configuration (`defined`) and observed reality (`detected`). Zero drift means the node matches its spec. |
| **Sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, preventing ad/malware connections. |
| **Tailscale** | A mesh VPN service providing secure private networking between nodes without open ports. |
| **Netboot.xyz** | A PXE boot menu offering network-based OS installation for x86 machines. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:10 PM EST.*
