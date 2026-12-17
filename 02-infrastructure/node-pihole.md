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

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7,9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`
- Raspberry Pis are excluded from netboot.xyz (`tag:!rpi`) and get a dedicated PXE prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Reverse Proxy & Tunnels

- **Caddy** listens on port 80, serving as the lab's HTTP reverse proxy.
- **autossh tunnel** (`raphael-tunnel`) forwards port 8090 to the Raphael web runner on `ai-master`, running under user `maynard`.
- Caddy data lives at `/opt/infra/caddy/data`.

### Installed Packages

The Ansible playbook ensures these are present: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled |
| `caddy` | 80 | `caddy.service` | enabled |
| `autossh` (tunnel) | 8090 | — | running |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`

### Profile Registration

In `profile_infra.yaml`, the node is `registered: true` with all three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) present in both `defined` and `detected` — no drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Forked The Lightning — Pi-hole's core DNS engine that replaced the older dnsmasq-only approach |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot files |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current PCs for booting |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting computers |
| **MAC** | Media Access Control — a unique hardware address assigned to every network interface |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops — ideal for persistent tunnels |
| **Tunnel** | A network technique that forwards traffic through an encrypted or intermediary path to reach a service on another machine |
| **Reverse Proxy** | A server that sits in front of other servers, forwarding client requests to the appropriate backend — here, Caddy routes HTTP traffic |
| **Drift** | A mismatch between what is *defined* (intended configuration) and what is *detected* (actual running state) |
| **Drop-in config** | A small configuration file placed in a directory (like `/etc/dnsmasq.d/`) that extends or overrides a larger service's settings without editing the main config |
| **Sinkhole** | In DNS context, a server that blocks or redirects unwanted domains (ads, trackers) instead of resolving them |
| **netboot.xyz** | A project providing network boot menus that let you install or boot various OSes over PXE |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:24 PM EST.*
