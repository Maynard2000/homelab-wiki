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

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- Provides a "Raspberry Pi Boot" PXE prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE (`/opt/infra/pxe`), owned by user `maynard`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling remote access to the AI interface from this node.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks in order:

1. **Install packages** — apt installs autossh, docker.io, docker-compose, tailscale.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare IPs.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — ensures `/opt/infra` tree exists.

### Systemd Units

Both core services run as systemd units:

- `pihole-FTL.service` — DNS resolution on port 53
- `caddy.service` — HTTP reverse proxy on port 80

Both are set to `enabled` (start on boot) and confirmed `running` by discovery.

### Network Wiring

| Port | Protocol | Function |
|------|----------|----------|
| 53 | UDP/TCP | DNS (Pi-hole FTL) |
| 80 | TCP | HTTP (Caddy reverse proxy) |
| 8090 | TCP | Autossh tunnel → ai-master |
| 69 | UDP | TFTP (PXE boot files) |

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined, detected, and running. No future roles are planned. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot Execution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to network devices |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware address of a network interface |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **RAG** | Retrieval-Augmented Generation — AI technique using document retrieval |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Drift** | Difference between declared intent and actual running state |
| **Sinkhole** | Redirecting blocked domains to a null/drop address |
| **Reverse Proxy** | Server that forwards requests to backend services |
| **Autossh** | Auto-restarting SSH wrapper for persistent tunnels |
| **FQDN** | Fully Qualified Domain Name — complete domain like `pihole.home` |
| **TLD** | Top-Level Domain — the `.home` or `.dev` suffix in a domain |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:19 AM EST.*
