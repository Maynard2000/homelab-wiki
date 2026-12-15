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

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- RPi clients get a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2` — ensures Raphael resolves locally

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config/data |
| `/opt/infra/caddy/data` | `maynard` | Caddy persistent data |
| `/opt/infra/pxe` | root | PXE boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. The tunnel runs as user `maynard` via `autossh`, maintaining connectivity for AI/RAG interface access through the Pi-hole node.

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`
- `pihole_upstreams`: `["1.1.1.1", "1.0.0.1"]`

The playbook loads secrets from `../vars/secrets.yml` and executes tasks in order: package install → Pi-hole config → dnsmasq drop-ins → directory creation → service management.

### Profile Registration

From `profile_infra.yaml`, the node is `registered: true` with all three roles both defined and detected — no drift. No future roles are planned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Forked The Light — Pi-hole's core DNS engine that replaces dnsmasq |
| **PXE** | Preboot eXecution Environment — booting a computer over the network instead of from a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot files |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware that starts your computer |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting hardware |
| **MAC** | Media Access Control — a unique hardware address assigned to every network interface |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops |
| **Tunnel** | Forwarding a port from one machine to another through an encrypted SSH connection |
| **Reverse Proxy** | A server that sits in front of other servers, routing incoming requests to the right backend |
| **Caddy** | A web server known for automatic HTTPS; here used as a lightweight reverse proxy |
| **dnsmasq** | A lightweight DNS and DHCP server; Pi-hole embeds it internally |
| **Drop-in config** | A small config file placed in a directory that gets automatically loaded alongside the main config |
| **Drift** | The difference between what's declared in config (defined) and what's actually running (detected) |
| **Sinkhole** | Deliberately blocking or redirecting DNS queries (e.g., ad domains resolve to nothing) |
| **Upstream DNS** | The external DNS servers a resolver forwards queries to when it doesn't have an answer locally |
| **systemd unit** | A service definition file that tells the init system how to start/stop/enable a program |
| **Ansible playbook** | A YAML file describing a sequence of automation tasks to configure a machine |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:38 PM EST.*
