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

- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them separately.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
- Pi clients receive a "Raspberry Pi Boot" prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/` directive.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, allowing local access to the AI interface through the pihole node.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `tunnel_user` | `maynard` |
| `ai_master_ip` | `ai-master.home` |

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) owned by user `maynard`.

### Task Flow

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree with correct ownership.

### Systemd Units

Both core services run as systemd units (`pihole-FTL.service`, `caddy.service`) in `enabled` state, ensuring they start on boot. The autossh tunnel is managed as a persistent connection.

### Network Wiring

- **Port 53 (UDP/TCP):** Primary DNS for all lab clients.
- **Port 80 (TCP):** HTTP reverse proxy via Caddy.
- **Port 69 (UDP):** TFTP for PXE boot file delivery.
- **Port 8090:** SSH tunnel endpoint to Raphael web runner on `ai-master`.
- **DHCP:** Pi-hole's built-in DHCP serves PXE boot options to the network.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **FTL** | Fast Telemetry Layer — Pi-hole's core engine handling DNS, DHCP, and blocking. |
| **PXE** | Preboot Execution Environment — protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; supports larger drives and faster boot. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices. |
| **dnsmasq** | Lightweight DNS/DHCP server; Pi-hole embeds it internally for DNS resolution. |
| **drop-in** | A small config file placed in a directory that extends or overrides a service's main configuration. |
| **autossh** | A program that periodically tests an SSH connection and restarts it if it dies — used for persistent tunnels. |
| **reverse proxy** | A server that forwards client requests to backend services, often handling TLS termination and routing. |
| **Caddy** | A web server known for automatic HTTPS; used here as the lab's reverse proxy. |
| **systemd** | The init system and service manager on modern Linux; manages which services start at boot. |
| **drift** | The difference between declared intent (defined) and observed reality (detected) — indicates config divergence. |
| **sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, preventing ad/malware connections. |
| **MAC prefix** | The first half of a MAC address identifying the hardware manufacturer; used here to detect Raspberry Pi

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:04 AM EST.*
