# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node is the homelab's **network infrastructure gateway**, serving three defined roles with zero drift between intent and reality:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a **native service host** (not containerized for core services), with Docker available for auxiliary workloads. It sits at `192.168.1.2` and acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

Architecture is straightforward: Pi-hole FTL handles DNS on port 53, Caddy handles HTTP on port 80, and dnsmasq drop-in configs extend Pi-hole's built-in dnsmasq for PXE boot and custom DNS records. An autossh tunnel provides access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090.

**Status:** `active` — defined, detected, and future states all align. Drift: **none**.

---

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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:
- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- Raspberry Pi clients get a dedicated boot prompt instead

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy binary & config |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddyfile & TLS certs |
| `/opt/infra/pxe/` | PXE boot images |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

---

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`). This provides the homelab owner with access to the AI interface from any device on the LAN without exposing the port on `ai-master` directly.

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks in order:

1. **Install packages** — apt with 3600s cache validity
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — JSON array via `dns.upstreams`
4. **Set local DNS hosts** — JSON array via `dns.hosts`
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`
6. **Create directory structure** — `/opt/infra/` tree with correct ownership
7. **Download PXE images** — Alpine Linux and netboot.xyz binaries to `/opt/infra/pxe/`

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS query processing, blocking, and logging |
| **PXE** | Preboot eXecution Environment — a protocol allowing computers to boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot images |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining the network |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole embeds it internally, and drop-in configs extend its behavior |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; the firmware layer that starts the OS boot process |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for hardware initialization before OS boot |
| **Caddy** | A web server focused on automatic HTTPS; here used as a reverse proxy to route HTTP traffic to internal services |
| **autossh** | A program that wraps SSH to automatically reconnect tunnels if they drop — used here for the Raphael tunnel |
| **RAG** | Retrieval-Augmented Generation — an AI technique that fetches relevant documents before generating a response |
| **sinkhole** | In DNS context, a server that deliberately blocks or redirects unwanted queries (ads, trackers) |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment |
| **MAC prefix** | The first half of a MAC address, identifying the hardware manufacturer — used here to recognize Raspberry Pi devices |
| **netboot.xyz** | A project providing network-bootable menus for installing various OSes without physical media |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:35 PM EST.*
