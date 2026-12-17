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

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7,9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Pi clients get a "Raspberry Pi Boot" prompt instead

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config/data |
| `/opt/infra/caddy/data` | `maynard` | Caddy persistent data |
| `/opt/infra/pxe` | root | TFTP boot files |

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and uses these key variables:

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`

### Task Flow

1. **Install packages** — apt installs autossh, docker, tailscale
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership
6. **Configure autossh tunnel** — maintains persistent SSH tunnel to `ai-master` on port 8090 for Raphael web runner access

### Autossh Tunnel

A named tunnel `raphael-tunnel` provides:

- **Description:** SSH Tunnel to Raphael Web Runner on ai-master
- **Port:** 8090
- **User:** `maynard`

This allows the Raphael AI interface to be reachable through the pihole node's network position.

### Drift Status

All three roles (dns-sinkhole, reverse-proxy, pxe-boot-server) are both defined and detected. No future roles are planned. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot Execution Environment — booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `pihole.home`) |
| **Drift** | Difference between declared intent and observed reality |
| **Sinkhole** | Deliberately blocking DNS resolution (here, for ads/trackers) |
| **Drop-in** | A small config file that extends a larger service's configuration |
| **Autossh** | Auto-restarting SSH wrapper that maintains persistent tunnels |
| **Netboot.xyz** | A PXE boot menu offering OS installers over the network |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:02 AM EST.*
