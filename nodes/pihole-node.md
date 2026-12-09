# Pi-hole Node

## Overview

The **Pi-hole Node** is a Raspberry Pi 4 Model B (Rev 1.1) serving as the homelab's DNS resolver, DHCP server, PXE boot server, and SSH tunnel endpoint. It sits at **192.168.1.2** on the local network and is fully managed via the Ansible playbook `homelab-iac/playbooks/pihole.yml`.

---

## Hardware Profile

| Attribute | Value |
|-----------|-------|
| **Node** | `pihole` (`192.168.1.2`) |
| **Model** | Raspberry Pi 4 Model B Rev 1.1 |
| **CPU** | 4× Cortex-A72 (aarch64), 1500 MHz |
| **RAM / Swap** | 2 GB zram swap (`zram0`) |
| **Storage** | 29.7 GB eMMC (`mmcblk0`) |
| **Ethernet** | `eth0` — 1000 Mb/s, MAC `dc:a6:32:4d:53:a4` |
| **Wi-Fi** | `wlan0` — down, MAC `dc:a6:32:4d:53:a5` |

---

## What Is Installed & Configured

The Ansible playbook installs and configures the following on this node:

| Component | Purpose |
|-----------|---------|
| **Pi-hole v6** | Network-wide ad-blocking DNS (DNS sinkhole) |
| **dnsmasq** (via Pi-hole FTL) | DHCP server + PXE/TFTP boot server |
| **autossh** | Persistent SSH tunnel to `ai-master` (`192.168.1.102`) |
| **Docker / docker-compose** | Container runtime for additional services |
| **Tailscale** | Mesh VPN connectivity |
| **Caddy** (reverse proxy) | Directory structure at `/opt/infra/caddy` |
| **PXE/TFTP infrastructure** | Boot file serving at `/opt/infra/pxe` |

---

## Service Details in Plain English

### 1. Pi-hole v6 — DNS & Ad Blocking

Pi-hole acts as the network's DNS resolver. Every DNS query from any device on the LAN goes through Pi-hole, which blocks requests to known ad/tracker domains before they resolve.

- **Upstream DNS servers:** `1.1.1.1` and `1.0.0.1` (Cloudflare)
- **Local DNS host entries** resolve these names directly to the Pi-hole node:

| Domain | Resolves To |
|--------|-------------|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

Pi-hole FTL is configured to load drop-in files from `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### 2. dnsmasq — DHCP & PXE Boot Server

dnsmasq runs embedded inside Pi-hole FTL and handles DHCP lease assignments and PXE network booting. Two custom drop-in config files are deployed:

**`02-pxe.conf`** — PXE/TFTP boot infrastructure:
- Matches client architecture (BIOS arch 0, EFI x86_64 arch 7/9)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and excludes them from netboot.xyz
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi devices
- Logs all DHCP activity

**`05-raphael-dns.conf`** — Additional DNS routing:
- Routes `raphael.home` to `192.168.1.2`

### 3. autossh — SSH Tunnel to ai-master

A persistent SSH tunnel named **`raphael-tunnel`** connects this node to `ai-master` (`192.168.1.102`) on **port 8090**, running under the `maynard` user account. This exposes the Raphael Web Runner service from ai-master through the Pi-hole node.

### 4. Docker & Tailscale

- **Docker/docker-compose** is installed for containerized workloads.
- **Tailscale** provides mesh VPN access, allowing the node to be reached remotely without port forwarding.

### 5. Caddy & PXE Directory Structure

The playbook creates the following directory tree under `/opt/infra/`, owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy reverse proxy root
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/caddy/config/` — Caddy configuration
- `/opt/infra/pxe/` — TFTP boot file root

---

## How It's Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `192.168.1.102` |
| `family_apps_ip` | `192.168.1.10` |
| `tunnel_user` | `maynard` |

### Data Flow

1. **DNS queries** from LAN devices → Pi-hole FTL (port 53) → blocked or forwarded to Cloudflare (`1.1.1.1` / `1.0.0.1`)
2. **DHCP requests** → dnsmasq (inside FTL) assigns leases; PXE clients receive netboot.xyz boot files via TFTP (port 69)
3. **SSH tunnel** → autossh maintains a persistent connection to `ai-master` (`192.168.1.102`), forwarding port 8090 for Raphael Web Runner access
4. **Remote access** → Tailscale provides WireGuard-based mesh VPN connectivity

### Playbook Task Sequence

1. Install packages: `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. Enable Pi-hole FTL to load `/etc/dnsmasq.d` drop-ins
3. Configure upstream DNS servers via `pihole-FTL --config`
4. Set local DNS host entries via `pihole-FTL --config`
5. Deploy custom dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`)
6. Create `/opt/infra` directory structure (caddy, pxe)
7. Download Alpine Linux netboot files for PXE serving

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:46 AM EST.*
