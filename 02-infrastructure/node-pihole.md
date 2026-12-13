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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Pi clients receive a "Raspberry Pi Boot" prompt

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

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

Task flow:
1. Install packages (apt)
2. Enable dnsmasq.d loading via `pihole-FTL --config`
3. Set upstream DNS servers
4. Set local DNS host records
5. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
6. Create `/opt/infra` directory structure
7. Download Alpine Linux (for PXE provisioning)
8. Configure autossh tunnel to `ai-master` on port 8090

### Autossh Tunnel

A persistent SSH tunnel (`raphael-tunnel`) forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`), enabling access to the AI/RAG interface through the pihole node.

### Drift Detection

The profile declares `drift: none` — all defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are detected as running, and no future roles are planned. The node is fully converged.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core engine that handles DNS filtering and DHCP |
| **PXE** | Preboot eXecution Environment — protocol for booting a computer over the network instead of from a local disk |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to deliver boot images |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining the network |
| **dnsmasq** | Lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs extend its behavior |
| **Caddy** | Web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **Reverse Proxy** | A server that sits in front of other servers, forwarding client requests to the appropriate backend |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops — used for persistent port forwarding |
| **DNS Sinkhole** | A DNS server that blocks (or redirects) requests to known ad/tracking domains |
| **Drift** | The difference between declared intent (defined) and observed reality (detected) — zero drift means perfect alignment |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the boot standard on UEFI-era machines |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting PCs |
| **MAC Prefix** | The first half of a MAC address that identifies the hardware manufacturer — used here to detect Raspberry Pi devices |
| **netboot.xyz** | A PXE boot menu that lets you choose what OS to install or boot from the network |
| **systemd Unit** | A service definition file that tells systemd how to start/stop/enable a daemon |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:48 AM EST.*
