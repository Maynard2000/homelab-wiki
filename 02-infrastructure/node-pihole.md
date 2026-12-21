# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node (`192.168.1.2`) is the homelab's network infrastructure gateway, handling three critical roles:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a native service host with Docker available for auxiliary workloads. It acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

**Architecture at a glance:**

- **Pi-hole FTL** handles DNS on port 53 (systemd unit `pihole-FTL.service`).
- **Caddy** handles HTTP on port 80 (systemd unit `caddy.service`).
- **[dnsmasq](/glossary#dnsmasq) drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE boot + TFTP serving |
| `05-raphael-dns.conf` | Explicit Raphael DNS pin |

**PXE configuration (`02-pxe.conf`):**

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.

### Reverse Proxy

Caddy runs as a systemd service on port 80, with its configuration and data stored under `/opt/infra/caddy/`.

### SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master.home`, running under the `maynard` user account.

## 3. Deployment & Wiring

### Installed Packages

The Ansible playbook (`pihole.yml`) installs:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infrastructure dir |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |

### Services Summary

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Playbook Execution

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. It performs these steps in order:

1. Install required packages (apt)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Deploy custom dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Ensure `/opt/infra` directory structure exists

Secrets are loaded from `../vars/secrets.yml`.

### Ports & Network

| Port | Protocol | Service |
|------|----------|---------|
| 53 | UDP/TCP | DNS (Pi-hole FTL) |
| 80 | TCP | HTTP (Caddy) |
| 8090 | TCP | SSH tunnel → ai-master |
| 69 | UDP | TFTP (PXE boot) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **PXE** | Preboot Execution Environment — allows a machine to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **FTL** | Fast Telemetry Layer — the core DNS engine inside Pi-hole that replaces dnsmasq in v5+ but still loads dnsmasq configs. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it for extended config options. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — used for persistent tunnels. |
| **Tailscale** | A mesh VPN service that creates private encrypted networks between devices without traditional port forwarding. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI x86_64 clients use `client-arch 7` or `9`. |
| **netboot.xyz** | A PXE boot menu that lets you chain-load various OS installers and tools over the network. |
| **Drift** | The difference between defined (intended) state and detected (actual) state in the homelab inventory. |
| **Sinkhole** | A DNS technique where blocked domains are resolved to a non-routable address, preventing ad/malware connections. |
| **Reverse Proxy** | A server that sits in front of backend services, routing incoming HTTP requests to the appropriate application. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:08 PM EST.*
