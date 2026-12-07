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
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`)
- Enables TFTP serving from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients
- Raspberry Pis are excluded from netboot.xyz and get their own boot path (`pxe-service=0`)

**`05-raphael-dns.conf`** — Additional DNS entry:
- Resolves `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (192.168.1.102), connecting as user `maynard`. This makes the Raphael service accessible on the Pi-hole node even though it runs elsewhere.

### 4. Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard` with subdirectories:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy` | Caddy reverse proxy root |
| `/opt/infra/caddy/data` | Caddy data storage |
| `/opt/infra/caddy/config` | Caddy configuration |
| `/opt/infra/pxe` | TFTP boot file root |

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, which targets `hosts: pihole` with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Task Flow

| Step | What Happens |
|------|--------------|
| 1 | Install packages: `autossh`, `docker.io`, `docker-compose`, `tailscale` |
| 2 | Enable Pi-hole v6 to load `/etc/dnsmasq.d/` via `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS to Cloudflare via `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS host entries via `pihole-FTL --config dns.hosts` |
| 5 | Copy dnsmasq drop-in files to `/etc/dnsmasq.d/` (notifies handler to restart `pihole-FTL`) |
| 6 | Create `/opt/infra` directory tree |
| 7 | Download Alpine Linux 3.24.4 (for PXE netboot support) |

### Network Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                              │
                              ├─ Blocked (ad/tracker domain) → NXDOMAIN
                              ├─ Local host entry → 192.168.1.2
                              └─ Upstream → 1.1.1.1 / 1.0.0.1
                              
LAN Device → DHCP request → Pi-hole FTL (dnsmasq)
                              │
                              ├─ RPi MAC → PXE service 0 (RPi boot)
                              ├─ BIOS client → netboot.xyz.kpxe via TFTP
                              └─ EFI client → netboot.xyz.efi via TFTP

External → :8090 → autossh tunnel → ai-master:8090 (Raphael Web Runner)
```

### Key Ports

| Port | Service | Notes |
|------|---------|-------|
| 53 | DNS (Pi-hole FTL) | All LAN DNS traffic |
| 67/68 | DHCP | dnsmasq embedded in FTL |
| 69 | TFTP | PXE boot file serving |
| 8090 | SSH tunnel | Forwarded to ai-master |

### PXE Netboot Integration

The `lab-runner/tools/stage_netboot.py` script stages Alpine 3.24.4 diskless RAM netboot profiles for Raspberry Pi nodes. It places `config.txt` and `cmdline.txt` in `/opt/infra/pxe/` and serves an APK overlay via HTTP from the same host. When a Pi boots with network boot enabled, it pulls these files via TFTP, boots Alpine into RAM (~60 seconds), and becomes discoverable by the lab automation.

---

## Summary

The Pi-hole Node is the homelab's network brain — it resolves all DNS, hands out DHCP leases, serves PXE boot images for bare-metal provisioning, and tunnels traffic to other nodes. A single Ansible playbook keeps it reproducible and declarative.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:54 AM EST.*
