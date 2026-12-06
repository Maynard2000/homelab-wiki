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
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP serving from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- Raspberry Pis get a separate boot prompt ("Raspberry Pi Boot")

**`05-raphael-dns.conf`** — Additional DNS entry:
- Resolves `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (192.168.1.102), connecting as user `maynard`. This makes the Raphael service accessible locally through the Pi-hole node.

### 4. Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard` with subdirectories:
- `/opt/infra/caddy/` (with `data/` and `config/` subdirs) — prepared for Caddy reverse proxy
- `/opt/infra/pxe/` — TFTP root for PXE boot files

---

## How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `pihole.yml` targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Execution order:

| Step | Task | Mechanism |
|------|------|-----------|
| 1 | Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) | `apt` module |
| 2 | Enable dnsmasq.d loading in Pi-hole FTL | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS servers | `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS host entries | `pihole-FTL --config dns.hosts` |
| 5 | Deploy dnsmasq drop-in files | `copy` to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL` |
| 6 | Create `/opt/infra` directory tree | `file` module, owner `maynard` |
| 7 | Download Alpine Linux 3.24.4 netboot assets | (truncated in source) |

### Network Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                              │
                              ├─ Blocked (ad/tracker domain) → NXDOMAIN
                              ├─ Local host entry → 192.168.1.2
                              └─ Upstream → 1.1.1.1 / 1.0.0.1
                              
LAN Device → DHCP request → pihole-FTL (dnsmasq)
                              │
                              ├─ x86 BIOS/EFI → netboot.xyz via TFTP
                              └─ Raspberry Pi → PXE prompt → Alpine netboot
                              
External → :8090 → autossh tunnel → ai-master:8090 (Raphael)
```

### Key Ports & Services

| Port | Service | Notes |
|------|---------|-------|
| 53 | DNS (pihole-FTL) | Primary DNS for LAN |
| 67/UDP | DHCP | Served by embedded dnsmasq |
| 69/UDP | TFTP | PXE boot file serving from `/opt/infra/pxe` |
| 8090 | SSH tunnel | Forwarded to `ai-master` via autossh |

### PXE Netboot Integration

The `stage_netboot.py` tool in `lab-runner/tools/` stages Alpine 3.24.4 diskless RAM netboot profiles for Raspberry Pi nodes. It places `config.txt` and `cmdline.txt` under `/opt/infra/pxe/` and serves an APK overlay via HTTP from the same host. The workflow: power on a Pi with network boot enabled → wait ~60s for Alpine RAM boot → run node discovery.

---

## Summary

The Pi-hole Node is a multi-role infrastructure anchor: it handles all DNS for the homelab (with ad blocking), serves DHCP and PXE boot for bare-metal provisioning, maintains an SSH tunnel to expose Raphael locally, and has directory scaffolding ready for a Caddy reverse proxy. Everything is declaratively managed through a single Ansible playbook, making the node reproducible and auditable.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:31 UTC.*
