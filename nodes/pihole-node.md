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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Raspberry Pis get a separate boot prompt ("Raspberry Pi Boot")

**`05-raphael-dns.conf`** — Local DNS override:
- Resolves `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (192.168.1.102), authenticated as user `maynard`. This makes the Raphael service accessible locally through the Pi-hole node.

### 4. Directory Structure & Reverse Proxy Prep

The playbook creates the following directory tree owned by `maynard`:

```
/opt/infra/
├── caddy/
│   ├── data/
│   └── config/
└── pxe/
```

The Caddy directories are staged for a reverse proxy configuration (Caddy is not yet fully deployed as a service here). The PXE directory serves as the TFTP root for network booting.

### 5. Alpine Linux Netboot Staging

The playbook downloads Alpine Linux 3.24.4 for Raspberry Pi arm64 netboot. The `stage_netboot.py` tool in `lab-runner/tools/` generates diskless RAM-boot profiles for Pi nodes, serving:
- TFTP root config (`config.txt` & `cmdline.txt`) from `/opt/infra/pxe`
- HTTP overlay at `http://192.168.1.2:<port>/autoinstall/<host>/<host>.apkovl.tar.gz`
- SSH key injection with passwordless sudo for discovered nodes

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

The playbook targets `hosts: pihole`, runs with `become: true` (root), and pulls secrets from `../vars/secrets.yml`.

### Task Flow

| Step | Action | Mechanism |
|------|--------|-----------|
| 1 | Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) | `apt` module |
| 2 | Enable Pi-hole FTL to read `/etc/dnsmasq.d/` | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS servers | `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS host entries | `pihole-FTL --config dns.hosts` |
| 5 | Deploy dnsmasq drop-in files | `copy` module → `/etc/dnsmasq.d/` |
| 6 | Create `/opt/infra` directory tree | `file` module (state: directory) |
| 7 | Download Alpine Linux netboot image | (truncated in playbook) |

A handler **restarts `pihole-FTL`** whenever dnsmasq configs change.

### Network Data Flow

```
LAN Device
    │
    ▼ (DNS query)
Pi-hole (192.168.1.2:53)
    │
    ├──► Blocked (ad/tracker domain)
    └──► Forwarded to 1.1.1.1 / 1.0.0.1
              │
              ▼
         Resolved IP returned

LAN Device (DHCP/PXE boot)
    │
    ▼ (DHCP discover)
Pi-hole FTL (dnsmasq)
    │
    ├──► Non-Pi client → netboot.xyz via TFTP (192.168.1.2:69)
    └──► Raspberry Pi → "Raspberry Pi Boot" prompt → Alpine netboot

External Access
    │
    ▼
localhost:8090 → autossh tunnel → ai-master (192.168.1.102) → Raphael Web Runner
```

### Key Ports

| Port | Service | Protocol |
|------|---------|----------|
| 53 | Pi-hole DNS | UDP/TCP |
| 67 | DHCP | UDP |
| 69 | TFTP (PXE boot) | UDP |
| 8090 | Raphael tunnel | TCP |

### Key Variables

| Variable | Value | Role |
|----------|-------|------|
| `pihole_ip` | 192.168.1.2 | This node |
| `family_apps_ip` | 192.168.1.10 | Family apps server |
| `ai_master_ip` | 192.168.1.102 | AI/tunnel target |
| `tunnel_user` | maynard | SSH/directory owner |

---

## Summary

The Pi-hole Node is a multi-role infrastructure anchor: it resolves all `.home` DNS for the lab, blocks ads network-wide, hands out DHCP leases, serves PXE boot images for bare-metal provisioning (including Alpine diskless netboot for Raspberry Pi workers), and tunnels Raphael's web interface through to the local network — all driven declaratively by one Ansible playbook.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:29 AM EST.*
