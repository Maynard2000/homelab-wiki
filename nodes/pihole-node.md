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

**`05-raphael-dns.conf`** — Additional DNS entry:
- Resolves `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` connects to `ai-master` (192.168.1.102) as user `maynard`, forwarding port **8090**. This provides access to the Raphael Web Runner service running on the AI master node.

### 4. Directory Structure

The playbook creates the following layout under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/` | Root infrastructure directory |
| `/opt/infra/caddy/` | Caddy reverse proxy root |
| `/opt/infra/caddy/data/` | Caddy data storage |
| `/opt/infra/caddy/config/` | Caddy configuration |
| `/opt/infra/pxe/` | TFTP boot file root |

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

The playbook targets `hosts: pihole`, runs with `become: true` (root), and pulls secrets from `../vars/secrets.yml`. Key variables defined inline include the node IP, upstream DNS servers, local host entries, dnsmasq config content, and autossh tunnel parameters.

### Task Flow (Ansible)

| Step | Task | Mechanism |
|------|------|-----------|
| 1 | Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) | `apt` module |
| 2 | Enable Pi-hole FTL to load `/etc/dnsmasq.d` | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS servers | `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS host entries | `pihole-FTL --config dns.hosts` |
| 5 | Deploy dnsmasq drop-in files | `copy` module → `/etc/dnsmasq.d/` |
| 6 | Create `/opt/infra` directory tree | `file` module (state: directory) |
| 7 | Download Alpine Linux netboot assets | (truncated in playbook) |

A handler restarts `pihole-FTL` whenever dnsmasq configs change.

### Network Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                              │
                              ├─ Blocked domain → NXDOMAIN
                              ├─ Local .home entry → 192.168.1.2
                              └─ External domain → 1.1.1.1 / 1.0.0.1
                              
LAN Device → DHCP request → pihole-FTL (dnsmasq)
                              │
                              ├─ x86 BIOS/UEFI → netboot.xyz via TFTP
                              └─ Raspberry Pi → "Raspberry Pi Boot" prompt

ai-master (192.168.1.102) ←── autossh tunnel (port 8090) ←── pihole
```

### PXE Boot Integration

The PXE infrastructure on this node supports the broader homelab netboot workflow. The `stage_netboot.py` tool (in `lab-runner/tools/`) stages Alpine Linux 3.24.4 diskless RAM netboot profiles for Raspberry Pi workers. It places `config.txt` and `cmdline.txt` into `/opt/infra/pxe/` and serves an HTTP overlay (`autoinstall` APK overlay archives) via a dedicated HTTP port. The Pi-hole node's TFTP root at `/opt/infra/pxe` is the shared boot file location for both x86 netboot.xyz clients and ARM Raspberry Pi workers like `pi4-worker-01` (192.168.1.196).

### Key Ports & Services

| Port | Service | Notes |
|------|---------|-------|
| 53 (UDP/TCP) | Pi-hole FTL DNS | Primary DNS for the network |
| 67 (UDP) | DHCP | Served by embedded dnsmasq |
| 69 (UDP) | TFTP | PXE boot file serving |
| 8090 | autossh forward | Tunnel to Raphael on ai-master |

---

## Summary

The Pi-hole Node is the homelab's network brain — it resolves all DNS, hands out IP addresses, serves PXE boot images for bare-metal provisioning, and maintains a persistent tunnel to the AI master for web runner access. All configuration is declarative via Ansible, making the node fully reproducible and version-controlled.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:01 UTC.*
