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
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them separately.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using the `maynard` user account.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `tunnel_user` | `maynard` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |

Secrets are loaded from `../vars/secrets.yml`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories owned by `maynard`:

- `/opt/infra` — base
- `/opt/infra/caddy` — Caddy config
- `/opt/infra/caddy/data` — Caddy data

### Task Flow

1. **Install packages** — apt with cache refresh (3600s TTL).
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree with correct ownership.

### Drift Detection

The `profile_infra.yaml` confirms zero drift: defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) match detected roles exactly. Both services are defined as enabled and detected as running. No future services are planned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handling — the core daemon of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; handles hardware initialization at boot on UEFI systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs (client-arch 0 in DHCP). |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally to handle DNS queries. |
| **autossh** | A program that wraps SSH to automatically reconnect if the tunnel drops — used for persistent port forwarding. |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service. |
| **systemd** | The init system and service manager on Linux; manages which services start at boot and stay running. |
| **drift** | The difference between what's *defined* (intended config) and what's *detected* (actual running state). Zero drift = perfect alignment. |
| **sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, effectively "swallowing" unwanted traffic. |
| **MAC prefix** | The first half of a MAC address (hardware address); used here to identify Raspberry Pi devices by manufacturer OUI. |
| **netboot.xyz** | A PXE boot menu that lets you install or boot various OSes over the network from a single entry point. |
| **Ansible playbook** | A YAML file describing automated tasks to configure a remote machine — the "how to set up this node" script. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:24 AM EST.*
