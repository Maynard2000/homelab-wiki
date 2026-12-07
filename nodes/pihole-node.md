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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- Raspberry Pis get a separate boot prompt ("Raspberry Pi Boot")

**`05-raphael-dns.conf`** — Local DNS override:
- Maps `raphael.home` → `192.168.1.2`

### 3. autossh — Persistent SSH Tunnels

The playbook configures an autossh tunnel named `raphael-tunnel` that forwards port **8090** to the Raphael Web Runner on `ai-master` (192.168.1.102), authenticated as user `maynard`. This makes the Raphael interface accessible locally through the Pi-hole node.

### 4. PXE/TFTP Boot Infrastructure

The directory `/opt/infra/pxe` serves as the TFTP root. The playbook also downloads Alpine Linux 3.24.4 boot assets. A companion tool (`stage_netboot.py`) can prepare hands-free Alpine diskless RAM netboot profiles for Raspberry Pi workers, staging:

- TFTP root config files (`config.txt`, `cmdline.txt`)
- HTTP overlay at `http://<pxe-host>:<port>/autoinstall/<hostname>/<hostname>.apkovl.tar.gz`
- SSH key injection with passwordless sudo

### 5. Caddy Reverse Proxy (Prepared)

The directory structure `/opt/infra/caddy/`, `/opt/infra/caddy/data/`, and `/opt/infra/caddy/config/` is created and owned by user `maynard`. This is the scaffold for a Caddy reverse proxy that fronts the `.home` domain services.

---

## How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `pihole.yml` runs against `hosts: pihole` with `become: true` (root). It pulls secrets from `../vars/secrets.yml` and executes these tasks in order:

| # | Task | Mechanism |
|---|------|-----------|
| 1 | Install packages | `apt`: autossh, docker.io, docker-compose, tailscale |
| 2 | Enable dnsmasq.d loading | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS | `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'` |
| 4 | Set local DNS hosts | `pihole-FTL --config dns.hosts '[...]'` |
| 5 | Deploy dnsmasq drop-ins | `ansible.builtin.copy` → `/etc/dnsmasq.d/` |
| 6 | Create directory tree | `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` |
| 7 | Download Alpine boot assets | (truncated in source) |

A handler **restarts `pihole-FTL`** whenever dnsmasq drop-in files change.

### Network Data Flow

```
LAN Device
    │
    ├── DNS query ──► Pi-hole (192.168.1.2:53)
    │                     ├── blocked? → NXDOMAIN
    │                     └── allowed? → forwards to 1.1.1.1 / 1.0.0.1
    │
    ├── DHCP request ──► pihole-FTL (embedded dnsmasq)
    │                     ├── x86 BIOS/EFI → netboot.xyz via TFTP
    │                     └── Raspberry Pi → "Raspberry Pi Boot" prompt
    │
    └── HTTP to *.home ──► Caddy reverse proxy (port 80/443)
                              └── proxies to local services or
                                  autossh tunnel → ai-master:8090
```

### Key Ports

| Port | Service | Notes |
|------|---------|-------|
| 53 | DNS (Pi-hole FTL) | UDP/TCP — all LAN DNS |
| 67 | DHCP | UDP — embedded in pihole-FTL |
| 69 | TFTP | UDP — PXE boot files from `/opt/infra/pxe` |
| 8090 | Raphael tunnel | Forwarded via autossh to ai-master |

### Key Paths

| Path | Purpose |
|------|---------|
| `/etc/dnsmasq.d/02-pxe.conf` | PXE boot logic |
| `/etc/dnsmasq.d/05-raphael-dns.conf` | Raphael DNS override |
| `/opt/infra/pxe/` | TFTP root for boot files |
| `/opt/infra/caddy/` | Caddy reverse proxy config & data |

---

## Summary

The Pi-hole Node is the homelab's network brain: it resolves all DNS, hands out DHCP leases, serves PXE boot images for bare-metal provisioning, and tunnels traffic to remote services — all from a single Raspberry Pi 4 managed declaratively by one Ansible playbook.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:36 AM EST.*
