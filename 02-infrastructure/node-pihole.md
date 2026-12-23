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

### dnsmasq Drop-in Files

Pi-hole v6's built-in dnsmasq is extended via drop-in configs deployed to `/etc/dnsmasq.d/`. The playbook first enables this path with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

Two drop-in files are managed:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`), and Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`, excluding Raspberry Pi devices.

**`05-raphael-dns.conf`** — Custom DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook (`pihole.yml`) installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` and subdirectories exist, owned by user `maynard`:

- `/opt/infra/caddy` — Caddy configuration root
- `/opt/infra/caddy/data` — Caddy data storage

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, running under user `maynard`.

## 3. Deployment & Wiring

### Service Summary

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — `apt` with cache refresh (3600s TTL).
2. **Enable dnsmasq.d** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — Copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`.

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Drift Monitoring

The node's status is tracked across three dimensions in `profile_infra.yaml`:

- **Defined** (operator intent): `active`
- **Detected** (machine reality): `active`
- **Future** (planned work): `active`
- **[Drift](/glossary#drift)**: **none** — all three states align, no corrective action needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FTL** | Fast Tentative Layer — the core DNS engine inside Pi-hole that handles query filtering and forwarding. |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole embeds internally; drop-in configs extend its behavior. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; UEFI systems use `.efi` boot files. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs; uses `.kpxe` boot files. |
| **autossh** | A program that wraps SSH to automatically reconnect tunnels if they drop. |
| **TTL** | Time To Live — in this context, a cache duration (3600 seconds) before Ansible re-checks package state. |
| **Drift** | The difference between what the operator *intends* (defined) and what the machine *actually runs* (detected). Zero drift means perfect alignment. |
| **Sinkhole** | A DNS technique where known ad/tracker domains are resolved to a non-routable address, effectively blocking them. |
| **Reverse Proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend based on the hostname or path. |
| **MAC Prefix** | The first half of a MAC address (hardware address); used here to identify Raspberry Pi devices for PXE exclusion. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:52 PM EST.*
