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
| `02-pxe.conf` | PXE boot server (TFTP, DHCP matching) |
| `05-raphael-dns.conf` | Explicit `address=/raphael.home/` override |

The PXE config (`02-pxe.conf`) enables TFTP serving from `/opt/infra/pxe` and handles boot for:

- **x86 BIOS clients** → `netboot.xyz.kpxe`
- **x86 EFI clients** → `netboot.xyz.efi`
- **Raspberry Pi clients** (matched by MAC prefix) → "Raspberry Pi Boot" service

Client architecture detection uses `dhcp-match` on `option:client-arch` (0 = BIOS, 7/9 = EFI x86_64). Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged separately to exclude them from netboot.xyz.

### Reverse Proxy & Tunnels

Caddy runs on port 80 as a systemd service. The node also maintains an **autossh tunnel** (`raphael-tunnel`) forwarding port 8090 to the Raphael web runner on `ai-master`.

### Directory Structure

The playbook ensures `/opt/infra` and subdirectories exist with proper ownership (`maynard` user):

- `/opt/infra` — base directory
- `/opt/infra/caddy` — Caddy configuration
- `/opt/infra/caddy/data` — Caddy data store

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh (3600s TTL)
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`
5. **Ensure directory structure** — `/opt/infra` tree with correct ownership
6. **Configure autossh tunnels** — persistent SSH tunnel to `ai-master`

The playbook references `../vars/secrets.yml` for sensitive variables and uses inventory variables (`pihole_ip`, `ai_master_ip`, `tunnel_user`).

### Drift Monitoring

The node's status is tracked across three dimensions:

- **Defined:** `active` (operator intent)
- **Detected:** `active` (machine-observed)
- **Future:** `active` (planned state)
- **Drift:** `none`

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected with no future additions planned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses |
| **FTL** | Faster Than Light — the core engine of Pi-hole that handles DNS query processing, blocking, and caching |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot files |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole embeds it internally and extends it via drop-in configs |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops — used for persistent tunnels |
| **drift** | The difference between what the operator *intends* (defined) and what the machine *actually does* (detected) |
| **sinkhole** | A DNS technique where blocked domains resolve to nothing (or a null address), preventing ad/malware connections |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; determines how a machine boots |
| **MAC prefix** | The first half of a MAC address (hardware address), used here to identify Raspberry Pi devices by manufacturer |
| **drop-in config** | A small configuration file placed in a directory where the main service reads additional settings without modifying the primary config |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:26 AM EST.*
