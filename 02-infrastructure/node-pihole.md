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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant. Additional entries include `telemetry.maynard-homelab.dev` and `kanban-dev.home`.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`).
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
- Raspberry Pis get a dedicated "Raspberry Pi Boot" PXE prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2` — ensures `raphael.home` resolves locally regardless of upstream behavior.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Under `/opt/infra/`, owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/pxe/` — PXE boot files served via TFTP

### Services

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, allowing local access to the AI interface through the pihole node.

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`.

**Key tasks in order:**

1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`).
2. Enable Pi-hole v6 dnsmasq.d loading via `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. Set upstream DNS via `pihole-FTL --config dns.upstreams`.
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`).
5. Create `/opt/infra` directory structure.
6. Configure Caddy, autossh tunnels, and PXE infrastructure.

### Port Summary

| Port | Protocol | Service |
|------|----------|---------|
| 53 | TCP/UDP | Pi-hole FTL (DNS) |
| 80 | TCP | Caddy (HTTP) |
| 8090 | TCP | Autossh → Raphael |
| 69 | UDP | TFTP (PXE) |

### Drift Monitoring

The `profile_infra.yaml` tracks three states — `defined` (operator intent), `detected` (observed reality), and `future` (planned). For pihole, all three report `active` with **no drift**, meaning the running system matches declared intent exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Fork The Lighttpd — the core engine of Pi-hole that handles DNS filtering and query logging. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs in `/etc/dnsmasq.d/` extend its behavior. |
| **autossh** | A program that wraps SSH to automatically reconnect if the tunnel drops — used here to keep port 8090 open. |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service. |
| **Drift** | The difference between what you *declared* the system should look like and what it *actually* looks like. Zero drift = perfect alignment. |
| **Sinkhole** | In networking, a "sinkhole" is a DNS server that blocks (blackholes) requests to known ad/tracker domains rather than resolving them. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI clients need a different boot file than legacy BIOS clients. |
| **netboot.xyz** | A PXE boot menu that lets you choose from many OS installers over the network. |
| **Tailscale** | A mesh VPN that lets devices reach each other securely across networks without open ports. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:49 PM EST.*
