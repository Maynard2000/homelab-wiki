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

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from standard PXE boot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Forces `raphael.home` to resolve to `192.168.1.2`.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and defines all configuration as vars:

- `pihole_ip`: `192.168.1.2`
- `pihole_upstreams`: Cloudflare resolvers
- `pihole_hosts`: Full DNS host list
- `dnsmasq_configs`: Drop-in file contents
- `autossh_tunnels`: Tunnel definitions (port 8090 → `ai-master`)

### Key Tasks

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`.
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree for Caddy and tunnels.

### Autossh Tunnel

A persistent SSH tunnel (`raphael-tunnel`) forwards port 8090 to the Raphael web runner on `ai-master`, enabling local access to the AI/RAG interface through the reverse proxy.

### Profile Registration

In `profile_infra.yaml`, the node is `registered: true` with all three roles matching between defined and detected states. No future roles are planned. The node participates in the infrastructure tier as a network services provider.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses |
| **FTL** | Faster Than Light — Pi-hole's core DNS engine (the daemon that replaces dnsmasq) |
| **PXE** | Preboot Execution Environment — protocol for booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used during PXE boot |
| **UEFI** | Unified Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **TLS** | Transport Layer Security — cryptographic protocol for encrypting network traffic |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `pihole.home`) |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **Reverse Proxy** | Server that forwards client requests to appropriate backend services |
| **Autossh** | SSH wrapper that automatically reconnects if the tunnel drops |
| **Drop-in** | A small config file placed in a directory to extend a larger service's config |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:58 PM EST.*
