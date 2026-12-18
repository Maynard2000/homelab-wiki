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

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (client-arch 0), EFI x86_64 (client-arch 7, 9)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- Pi clients get a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config/data |
| `/opt/infra/caddy/data` | `maynard` | Caddy persistent data |
| `/opt/infra/pxe` | — | PXE boot files (TFTP root) |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, allowing local access to the AI interface through the pihole node.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`
6. **Set up autossh tunnel** — persistent tunnel to `ai-master` on port 8090

Secrets are loaded from `../vars/secrets.yml`.

### Node Registration

The node is `registered: true` in `profile_infra.yaml` with all three roles matching between defined and detected state. No future roles or services are planned. The `loaded_models` list is empty (no ML workloads on this node).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Forked The Lighttpd — Pi-hole's core DNS engine that replaces dnsmasq in modern versions |
| **PXE** | Preboot Execution Environment — booting a machine over the network instead of from local disk |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used during PXE boot to send boot images |
| **UEFI / EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; allows booting from GPT disks |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC hardware initialization |
| **dnsmasq** | Lightweight DNS/DHCP server that Pi-hole embeds internally for local records and DHCP |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) — indicates config divergence |
| **Sinkhole** | Redirecting unwanted traffic (ads, trackers) to a dead end so it never reaches the client |
| **MAC prefix** | First half of a MAC address (e.g., `dc:a6:32`) that identifies a hardware vendor — used here to detect Raspberry Pis |
| **netboot.xyz** | A universal network boot menu that lets you choose what OS to install over the network |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:58 AM EST.*
