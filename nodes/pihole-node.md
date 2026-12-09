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

Pi-hole FTL is configured to load drop-in configuration files from `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### 2. dnsmasq Drop-in Configs

Two custom dnsmasq configuration files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf` — PXE/TFTP Boot Server**

This config enables network booting for x86 machines (BIOS and UEFI) while excluding Raspberry Pi devices by MAC address. Key behaviors:

- Matches client architectures: BIOS (arch 0), EFI x86_64 (arch 7 and 9)
- Excludes Raspberry Pis via MAC prefix matching (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) from `192.168.1.2`
- Logs DHCP activity

**`05-raphael-dns.conf` — Raphael DNS Override**

- Routes `raphael.home` to `192.168.1.2` via dnsmasq address directive

### 3. autossh — SSH Tunnel to ai-master

A persistent SSH tunnel named **`raphael-tunnel`** connects this node to `ai-master` (`192.168.1.102`):

- **Tunnel user:** `maynard`
- **Local port:** `8090`
- **Purpose:** Provides access to the Raphael Web Runner service running on ai-master

### 4. Caddy Reverse Proxy

The directory structure `/opt/infra/caddy` (with `data/` and `config/` subdirectories) is provisioned for Caddy reverse proxy use. All directories are owned by user `maynard`.

### 5. PXE/TFTP Infrastructure

The directory `/opt/infra/pxe` serves as the TFTP root for network boot files. The playbook downloads Alpine Linux netboot images to this location.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Playbook Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare resolvers
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with `.home` domain entries
5. **Deploy dnsmasq drop-ins** — Copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy/{data,config}`, `/opt/infra/pxe` owned by `maynard`
7. **Download PXE boot images** — Alpine Linux netboot files to `/opt/infra/pxe`

### Data Flow Summary

- **DNS queries** from LAN devices → Pi-hole FTL (port 53) → blocked or forwarded to Cloudflare upstreams
- **DHCP/PXE requests** → dnsmasq (via FTL) → architecture match → TFTP serves netboot.xyz from `/opt/infra/pxe`
- **SSH tunnel** → autossh maintains persistent connection to `ai-master` (`192.168.1.102`) on port `8090`
- **VPN** → Tailscale provides mesh network access independent of local LAN

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:13 PM EST.*
