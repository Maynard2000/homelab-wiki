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

Pi-hole FTL is configured to load drop-in files from `/etc/dnsmasq.d` (`misc.etc_dnsmasq_d true`), allowing custom dnsmasq configuration to extend Pi-hole's behavior.

### 2. dnsmasq Drop-in Configs — PXE Boot & DNS

Two custom dnsmasq configuration files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf` — PXE/TFTP Boot Server**

This configures Pi-hole's built-in dnsmasq to act as a PXE boot server for network booting new machines:

- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`) and excludes them from netboot.xyz
- Enables TFTP serving from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi machines
- Logs DHCP activity

**`05-raphael-dns.conf` — Raphael DNS Override**

- Routes `raphael.home` to `192.168.1.2` via dnsmasq address directive

### 3. autossh — SSH Tunnel to ai-master

A persistent SSH tunnel named **`raphael-tunnel`** is established to `ai-master` (`192.168.1.102`):

- **Port:** 8090
- **Purpose:** Exposes the Raphael Web Runner running on `ai-master` through the Pi-hole node
- **User:** `maynard`
- **Description:** SSH Tunnel to Raphael Web Runner on ai-master

### 4. Caddy — Reverse Proxy Infrastructure

The directory structure for a Caddy reverse proxy is provisioned under `/opt/infra/caddy/`:

- `/opt/infra/caddy/` — root
- `/opt/infra/caddy/data/` — TLS certificates and runtime data
- `/opt/infra/caddy/config/` — Caddyfile and configuration

All directories are owned by user `maynard`.

### 5. PXE/TFTP Infrastructure

Boot files are served from `/opt/infra/pxe/`, owned by `maynard`. The playbook downloads Alpine Linux netboot files to support OS provisioning.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

The playbook targets `hosts: pihole`, runs with `become: true` (root), and pulls secrets from `../vars/secrets.yml`.

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Data Flow Summary

1. **DNS queries** from LAN devices → Pi-hole FTL (port 53) → upstream Cloudflare (`1.1.1.1` / `1.0.0.1`)
2. **DHCP/PXE requests** → dnsmasq (via FTL) → TFTP boot files from `/opt/infra/pxe`
3. **Raphael Web Runner access** → `autossh` tunnel on port 8090 → `ai-master` (`192.168.1.102`)
4. **Remote access** → Tailscale mesh VPN overlay

### Playbook Task Flow

1. Install packages: `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. Enable Pi-hole FTL to load `/etc/dnsmasq.d` drop-ins
3. Configure upstream DNS servers via `pihole-FTL --config`
4. Set local DNS host entries via `pihole-FTL --config`
5. Deploy custom dnsmasq drop-in files (PXE, Raphael DNS)
6. Create `/opt/infra` directory structure (caddy, pxe)
7. Download netboot files for PXE serving
8. Configure autossh tunnel to `ai-master`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:59 AM EST.*
