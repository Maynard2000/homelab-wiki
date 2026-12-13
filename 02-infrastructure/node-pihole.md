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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients
- Raspberry Pi clients receive a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy binary & config |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddyfile & TLS certs |
| `/opt/infra/pxe/` | PXE boot images & TFTP root |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

---

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 (DNS) | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 (HTTP) | `caddy.service` | enabled/running |

### Autossh Tunnels

A persistent SSH tunnel (`raphael-tunnel`) forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`). The tunnel runs as user `maynard` via `autossh` for automatic reconnection.

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

Task flow:
1. Install packages (`apt`)
2. Enable dnsmasq.d loading (`pihole-FTL --config`)
3. Set upstream DNS servers
4. Set local DNS host records
5. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
6. Create `/opt/infra` directory structure
7. Download Alpine Linux (for PXE boot media)

### Drift Detection

The profile declares `pihole-FTL` and `caddy` as defined services. Discovery confirms both are running on their expected ports. No future services are planned. Drift calculation: **none** — intent matches reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telephony Handlers — the core engine of Pi-hole that performs DNS filtering and resolution |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images |
| **UEFI/EFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; the firmware that starts a computer |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs in `/etc/dnsmasq.d/` extend its behavior |
| **Reverse Proxy** | A server that sits in front of other servers, forwarding client requests to the appropriate backend |
| **Caddy** | A web server focused on automatic HTTPS; used here as the reverse proxy |
| **Autossh** | A tool that wraps SSH to create automatically-reconnecting tunnels when connections drop |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment |
| **Sinkhole** | In DNS context, a server that blocks or redirects unwanted domain queries (ads, trackers) rather than resolving them |
| **Tailscale** | A mesh VPN that creates private encrypted networks between devices without complex configuration |
| **MAC Address** | Media Access Control address — a unique hardware identifier burned into a network interface, used here to identify Raspberry Pi devices |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:52 AM EST.*
