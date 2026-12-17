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

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`).
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot.xyz.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2` — ensures Raphael resolves locally regardless of Pi-hole blocklists.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | running |
| `caddy` | 80 | `caddy.service` | running |

Both services are enabled at boot and confirmed running by discovery.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE (`/opt/infra/pxe`), owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and defines all configuration as inline vars.

**Key tasks in order:**

1. Install packages (`apt` with cache refresh).
2. Enable `/etc/dnsmasq.d` loading via `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. Set upstream DNS via `pihole-FTL --config dns.upstreams`.
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`).
5. Ensure `/opt/infra` directory structure.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`. This provides access to the AI/RAG interface through the pihole node.

### PXE Boot Wiring

| Component | Detail |
|-----------|--------|
| TFTP root | `/opt/infra/pxe` |
| BIOS boot file | `netboot.xyz.kpxe` |
| EFI boot file | `netboot.xyz.efi` |
| Excluded devices | Raspberry Pi (by MAC) |

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected. No future roles are planned. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handling — the core engine of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot files. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI systems to boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC boot (client-arch 0). |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole embeds internally to handle local DNS and DHCP. |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service. |
| **autossh** | A program that maintains a persistent SSH tunnel, automatically reconnecting if the connection drops. |
| **Drift** | The difference between what is declared (intent) and what is actually running (reality). |
| **Sinkhole** | A DNS technique where blocked domains resolve to nowhere, preventing ads/trackers from loading. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface, used here to identify device types. |
| **Tailscale** | A mesh VPN that creates a private network between devices without open ports on the internet. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:04 AM EST.*
