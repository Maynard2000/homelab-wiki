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

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them separately.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` for BIOS and `netboot.xyz.efi` for EFI clients (excluding RPi).

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` with subdirectories for `caddy`, `caddy/data`, and `pxe`, owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and performs:

1. Package installation (apt).
2. Pi-hole v6 config via `pihole-FTL --config` commands.
3. dnsmasq drop-in deployment with handler-triggered restart.
4. Directory scaffolding under `/opt/infra/`.
5. Autossh tunnel setup for Raphael web runner access on port 8090.

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |
| `tunnel_port` | `8090` |

### Drift Monitoring

The profile tracks three states — `defined`, `detected`, and `future` — for roles, services, and overall status. All three currently report `active` with no drift, meaning the machine's observed reality matches operator-authored intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **FTL** | Fast Telephony Layer — the core engine of Pi-hole that handles DNS query processing, blocking, and caching. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot images. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **Caddy** | A web server that functions as a reverse proxy, routing HTTP requests to backend services. |
| **autossh** | A program that wraps SSH to automatically reconnect if the tunnel drops. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; supports larger boot partitions and secure boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC hardware initialization. |
| **drift** | The difference between declared intent (`defined`) and observed reality (`detected`); zero drift means perfect alignment. |
| **sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, preventing ad/tracker connections. |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that fetches relevant documents before generating a response. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:33 PM EST.*
