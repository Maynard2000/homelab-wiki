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

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from generic PXE boot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`.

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

The playbook ensures `/opt/infra` exists with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and performs these key tasks:

1. **Package installation** — apt with cache refresh.
2. **Pi-hole v6 config** — enables `/etc/dnsmasq.d` loading and sets upstream DNS via `pihole-FTL --config`.
3. **dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
4. **Directory scaffolding** — creates `/opt/infra` tree for Caddy and tunnel artifacts.

### Autossh Tunnel

A persistent SSH tunnel (`raphael-tunnel`) forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`. This allows Caddy on `pihole` to reverse-proxy AI requests to the remote inference stack.

### Network Wiring Summary

| Port | Protocol | Purpose |
|------|----------|---------|
| 53 | UDP/TCP | DNS (Pi-hole FTL) |
| 80 | TCP | HTTP (Caddy reverse proxy) |
| 8090 | TCP | SSH tunnel → Raphael web runner |
| 69 | UDP | TFTP (PXE boot files) |

### Profile Registration

From `profile_infra.yaml`, the node is `registered: true` with all three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) both defined and detected — no drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Faster Than Light — the core engine of Pi-hole that handles DNS filtering, query logging, and DHCP. |
| **PXE** | Preboot eXecution Environment — a protocol allowing computers to boot from a network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **Caddy** | A web server that functions as a reverse proxy, forwarding HTTP requests to backend services. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — used for persistent tunnels. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI x86_64 refers to 64-bit UEFI boot clients. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC booting. |
| **MAC** | Media Access Control — a unique hardware identifier assigned to network interfaces; used here to identify Raspberry Pi devices. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) in the IaC state model. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files rather than manual setup. |
| **netboot.xyz** | A PXE boot menu that lets machines boot various OS installers or tools over the network. |
| **Reverse Proxy** | A server that sits in front of backend services, routing incoming requests to the appropriate destination. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:07 PM EST.*
