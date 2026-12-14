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
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients via `dhcp-match`.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP serving from `/opt/infra/pxe`.
- Routes non-RPi BIOS clients to `netboot.xyz.kpxe` and EFI clients to `netboot.xyz.efi`, both served from `192.168.1.2`.
- Raspberry Pi clients get a separate prompt: `"Raspberry Pi Boot"`.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Directory Structure

The playbook ensures the following layout under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy` | Caddy root |
| `/opt/infra/caddy/data` | Caddy data store |
| `/opt/infra/caddy/config` | Caddy config |
| `/opt/infra/pxe` | PXE/TFTP boot files |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`

Task flow:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with JSON array.
5. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`.
6. **Create directory structure** — `/opt/infra/` tree with correct ownership.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling access to the AI/RAG interface through the pihole node.

### Drift Detection

The `profile_infra.yaml` state semantics confirm zero drift: defined roles match detected roles exactly (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`), and both services are confirmed running on their expected ports.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses. |
| **FTL** | Fork The Lightning — the core DNS engine of Pi-hole that replaces dnsmasq internally. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; handles hardware initialization at boot on UEFI systems. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware boot (client-arch 0 in DHCP matching). |
| **MAC** | Media Access Control — a unique hardware address assigned to network interfaces, used here to identify Raspberry Pi devices. |
| **FQDN** | Fully Qualified Domain Name — a complete domain name specifying its exact location (e.g., `pihole.home`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines. |
| **autossh** | A wrapper around SSH that automatically restarts the connection if it drops — used for persistent tunnels. |
| **reverse proxy** | A server that forwards client requests to the appropriate backend service, hiding internal topology. |
| **Caddy** | A web server known for automatic HTTPS; here used as the homelab's HTTP reverse proxy. |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole embeds it internally, and drop-in configs extend its behavior. |
| **drift** | The difference between declared intent (defined) and observed reality (detected) — zero drift means perfect alignment. |
| **sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, effectively "swallowing" unwanted traffic. |
| **systemd unit** | A service definition file managed by systemd, the init system controlling which services run on boot. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:49 AM EST.*
