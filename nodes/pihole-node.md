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

Additionally, a dnsmasq drop-in (`05-raphael-dns.conf`) adds a specific address override:

- `address=/raphael.home/192.168.1.2`

### 2. dnsmasq — DHCP & PXE Boot Server

Pi-hole FTL embeds dnsmasq, which is extended via drop-in configs in `/etc/dnsmasq.d/`. The playbook deploys `02-pxe.conf` which configures:

- **DHCP matching** for BIOS (client-arch 0) and EFI x86_64 (client-arch 7/9) clients
- **Raspberry Pi MAC exclusion** — devices with MAC prefixes `dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, and `2c:cf:67:` are tagged as `rpi` and excluded from netboot.xyz PXE boot
- **TFTP server** enabled with root at `/opt/infra/pxe`
- **PXE boot files:** `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) served from `192.168.1.2`

### 3. autossh — SSH Tunnel to ai-master

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). The tunnel runs as user `maynard` and is kept alive by autossh.

### 4. Caddy — Reverse Proxy (Directory Structure)

The playbook provisions the Caddy directory layout under `/opt/infra/caddy/` with subdirectories for `data` and `config`, owned by user `maynard`.

### 5. PXE/TFTP Infrastructure

The `/opt/infra/pxe` directory serves as the TFTP root for network booting. The playbook downloads Alpine Linux netboot files into this path.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Ports & Data Flows

| Port / Protocol | Service | Direction |
|-----------------|---------|-----------|
| **53** (UDP/TCP) | Pi-hole DNS | LAN → pihole |
| **67/68** (UDP) | DHCP | LAN → pihole |
| **69/UDP** | TFTP (PXE boot) | LAN → pihole |
| **8090** | Raphael tunnel | pihole → `ai-master` (`192.168.1.102`) |

### Playbook Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — five `.home` entries via `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`
6. **Create directory structure** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}`
7. **Download PXE boot files** — Alpine Linux netboot images to `/opt/infra/pxe`

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:52 AM EST.*
