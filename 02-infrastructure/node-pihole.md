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

### dnsmasq Drop-in Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) from `192.168.1.2`
- Raspberry Pis get a separate boot prompt ("Raspberry Pi Boot")

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and performs:

1. **Package install** — apt with cache refresh
2. **Pi-hole v6 config** — CLI-based upstream and dnsmasq.d toggle
3. **dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`
4. **Directory structure** — creates `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`

### Key Paths

| Path | Purpose |
|------|---------|
| `/etc/dnsmasq.d/` | Custom dnsmasq drop-ins |
| `/opt/infra/pxe` | TFTP root for PXE boot files |
| `/opt/infra/caddy` | Caddy config and data |

### Systemd Units

Both core services run as systemd units (`pihole-FTL.service`, `caddy.service`) with `state: enabled`, ensuring they start on boot. The autossh tunnel is managed separately.

### Network Wiring

- **DNS:** All lab clients point to `192.168.1.2:53`
- **HTTP:** Caddy listens on `:80` for reverse-proxy routing
- **TFTP:** Serves PXE boot on port 69 (implied by `enable-tftp`)
- **Tunnel:** Port 8090 forwarded to `ai-master` Raphael web runner

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Faster Than Light — the core engine of Pi-hole that handles DNS resolution and filtering |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot files |
| **UEFI / EFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; the firmware that starts your computer |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting hardware |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally to resolve local hostnames |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **autossh** | A tool that maintains a persistent SSH tunnel, automatically reconnecting if the connection drops |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what's actually running (`detected`) |
| **Sinkhole** | A DNS server that blocks (or "sinks") requests to known ad/tracker domains, preventing them from loading |
| **MAC prefix** | The first half of a MAC address (hardware address), used here to identify Raspberry Pi devices by manufacturer |
| **netboot.xyz** | A project providing network-bootable menus that let you install OSes or boot tools without physical media |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:01 PM EST.*
