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

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE boot server config |
| `05-raphael-dns.conf` | Explicit Raphael DNS override |

**`02-pxe.conf`** enables TFTP serving from `/opt/infra/pxe` and configures DHCP boot for BIOS and EFI x86_64 clients via `netboot.xyz`. Raspberry Pi MAC addresses are matched separately with a dedicated PXE prompt.

**`05-raphael-dns.conf`** provides an explicit address override mapping `raphael.home` to `192.168.1.2`.

### PXE Boot Server

The PXE configuration supports:

- **BIOS clients** → `netboot.xyz.kpxe`
- **EFI x86_64 clients** → `netboot.xyz.efi`
- **Raspberry Pi devices** (matched by MAC prefix) → dedicated boot prompt

TFTP root is `/opt/infra/pxe`.

### Reverse Proxy & Tunnels

Caddy serves as the HTTP reverse proxy on port 80. An autossh tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Directory Structure

The playbook ensures the following directory tree under `/opt/infra/`:

- `/opt/infra` — base directory (owner: `maynard`)
- `/opt/infra/caddy` — Caddy config root
- `/opt/infra/caddy/data` — Caddy data persistence
- `/opt/infra/pxe` — TFTP boot files

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — Pi-hole v6 CLI config
3. **Set upstream DNS** — via `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree with correct ownership

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected. No future roles are planned. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot eXecution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to network clients |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **RAG** | Retrieval-Augmented Generation — AI pattern combining search with generation |
| **Drift** | Mismatch between declared intent and observed reality |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **Reverse Proxy** | Server that forwards requests to backend services (like Caddy here) |
| **Autossh** | SSH wrapper that automatically reconnects if the tunnel drops |
| **Drop-in** | Additional config file loaded by a service alongside its main config |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:56 AM EST.*
