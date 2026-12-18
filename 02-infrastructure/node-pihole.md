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

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`).
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
- Pi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN connectivity

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories:

- `/opt/infra/caddy/` — Caddy configuration
- `/opt/infra/caddy/data/` — Caddy persistent data

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. This is managed by `autossh` to maintain resilience across network interruptions.

### Ansible Playbook

The node is provisioned via `pihole.yml`:

- **Hosts:** `pihole`
- **Become:** `true` (root)
- **Vars file:** `../vars/secrets.yml`
- **Key tasks:**
  1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`)
  2. Enable Pi-hole v6 dnsmasq.d loading
  3. Configure upstream DNS servers
  4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
  5. Create `/opt/infra` directory structure

### Role Alignment

| State | Roles |
|-------|-------|
| Defined | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Detected | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Future | *(none)* |

All defined roles are detected — no drift present.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses. |
| **FTL** | Forked The Light — Pi-hole's core DNS engine, a fork of dnsmasq with added blocking and analytics. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot images. |
| **EFI** | Extensible Firmware Interface — the modern successor to BIOS; handles hardware initialization on UEFI systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs. |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card. |
| **autossh** | A program that wraps SSH and automatically reconnects if the tunnel drops. |
| **Caddy** | A web server that acts as a reverse proxy, forwarding HTTP requests to the correct backend service. |
| **Tailscale** | A mesh VPN that creates a private network between devices without complex firewall rules. |
| **Drift** | The difference between what is *defined* (intended) and what is *detected* (actually running). |
| **Sinkhole** | In DNS context, a server that blocks or redirects unwanted queries (ads, trackers) rather than resolving them. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name including the top-level domain (e.g., `pihole.home`). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:57 AM EST.*
