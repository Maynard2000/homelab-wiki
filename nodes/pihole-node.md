# Pi-hole Node

## Overview

The **Pi-hole Node** is a Raspberry Pi 4 Model B (Rev 1.1) serving as the homelab's DNS resolver, DHCP server, PXE boot server, and SSH tunnel endpoint. It sits at **192.168.1.2** on the local network and is fully managed via the Ansible playbook `homelab-iac/playbooks/pihole.yml`.

---

## Hardware Profile

| Attribute | Value |
|-----------|-------|
| **Hostname** | `pihole` |
| **IP Address** | `192.168.1.2` |
| **Model** | Raspberry Pi 4 Model B Rev 1.1 |
| **CPU** | 4× Cortex-A72 (aarch64), 1500 MHz |
| **RAM** | 2 GB zram swap (`zram0`) |
| **Storage** | 29.7 GB eMMC (`mmcblk0`) |
| **Ethernet** | `eth0` — 1000 Mb/s, MAC `dc:a6:32:4d:53:a4` (bcmgenet) |
| **Wi-Fi** | `wlan0` — down (brcmfmac) |

---

## What Is Installed & Configured

The Ansible playbook installs and configures the following on this node:

| Component | Purpose |
|-----------|---------|
| **Pi-hole v6** | Network-wide ad-blocking DNS (DNS sinkhole) |
| **dnsmasq** (via Pi-hole FTL) | DHCP server + PXE/TFTP boot server |
| **autossh** | Persistent SSH tunnel to `ai-master` (192.168.1.102) |
| **Docker / docker-compose** | Container runtime for additional services |
| **Tailscale** | Mesh VPN connectivity |
| **Caddy** (reverse proxy) | Directory structure prepared at `/opt/infra/caddy` |
| **PXE/TFTP infrastructure** | Boot file serving at `/opt/infra/pxe` |

---

## Service Details in Plain English

### 1. Pi-hole v6 — DNS & Ad Blocking

Pi-hole acts as the network's DNS resolver. Every DNS query from any device on the LAN goes through Pi-hole, which blocks requests to known ad/tracker domains before they resolve.

- **Upstream DNS servers:** `1.1.1.1` and `1.0.0.1` (Cloudflare)
- **Local DNS host entries** resolve these names directly to the Pi-hole node:

| Domain | Resolves To |
|--------|-------------|
| `pihole.home` | 192.168.1.2 |
| `jellyfin.home` | 192.168.1.2 |
| `immich.home` | 192.168.1.2 |
| `raphael.home` | 192.168.1.2 |
| `wiki.home` | 192.168.1.2 |

This means services like Jellyfin, Immich, Raphael, and the Wiki are all reachable via `.home` domains pointing at this node (likely through a reverse proxy or port-forward layer).

### 2. dnsmasq Drop-in Configs — DHCP & PXE Boot

Pi-hole v6 uses `pihole-FTL` which embeds dnsmasq. The playbook enables loading of `/etc/dnsmasq.d/` drop-ins and deploys two custom config files:

**`02-pxe.conf`** — PXE network boot support:
- Matches client architectures (BIOS, EFI x86_64) via DHCP option 93
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`)
- Enables TFTP serving from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- Raspberry Pis are excluded from netboot.xyz and get their own boot path via `pxe-service=0`

**`05-raphael-dns.conf`** — Local DNS override:
- Maps `raphael.home` to `192.168.1.2` at the dnsmasq level

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** forwards port **8090** to the Raphael Web Runner on `ai-master` (192.168.1.102), connecting as user `maynard`. This makes the Raphael service accessible through the Pi-hole node.

### 4. Directory Structure

The playbook creates the following layout under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/` | Root infrastructure directory |
| `/opt/infra/caddy/` | Caddy reverse proxy root |
| `/opt/infra/caddy/data/` | Caddy certificate/data storage |
| `/opt/infra/caddy/config/` | Caddy configuration |
| `/opt/infra/pxe/` | TFTP boot file root |

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, which targets `hosts: pihole` with `become: true` (root privileges). It pulls secrets from `../vars/secrets.yml`.

### Task Flow

| Step | What It Does |
|------|-------------|
| Install packages | `apt` installs `autossh`, `docker.io`, `docker-compose`, `tailscale` |
| Enable dnsmasq.d | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| Set upstreams | `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'` |
| Set local hosts | `pihole-FTL --config dns.hosts '[...]'` |
| Deploy drop-ins | Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/` |
| Create directories | Ensures `/opt/infra/{caddy,pxe}` tree exists |
| Notify handler | Restarts `pihole-FTL` after config changes |

### Network Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                              │
                              ├─ Blocked (ad/tracker domain)
                              └─ Forwarded → 1.1.1.1 / 1.0.0.1
                              
LAN Device → DHCP request → Pi-hole FTL (dnsmasq)
                              │
                              ├─ RPi MAC → PXE boot path (TFTP /opt/infra/pxe)
                              └─ x86 BIOS/EFI → netboot.xyz via TFTP

External → :8090 → autossh tunnel → ai-master:8090 (Raphael)
```

### Key Ports

| Port | Service | Notes |
|------|---------|-------|
| 53 | DNS (Pi-hole FTL) | All LAN DNS traffic |
| 67/68 | DHCP | Served by embedded dnsmasq |
| 69 | TFTP | PXE boot files from `/opt/infra/pxe` |
| 8090 | SSH tunnel | Forwarded to `ai-master` for Raphael |

### PXE Boot Integration

The `stage_netboot.py` tool in `lab-runner/tools/` stages Alpine Linux 3.24.4 diskless RAM netboot profiles for Raspberry Pi 4/5 nodes. It places `config.txt` and `cmdline.txt` in `/opt/infra/pxe/` and serves an `apkovl.tar.gz` overlay via HTTP. After boot, the node gets SSH access with passwordless sudo, ready for automated discovery by Raphael.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:33 UTC.*
