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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients
- Raspberry Pis are excluded from netboot.xyz and get their own boot path (`pxe-service=0`)

**`05-raphael-dns.conf`** — Additional DNS entry:
- Resolves `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent connection to `ai-master` (192.168.1.102) on port **8090**, running under the `maynard` user account. This exposes the Raphael Web Runner service running on ai-master through the Pi-hole node.

### 4. Directory Structure

The playbook creates the following layout under `/opt/infra/`, all owned by `maynard`:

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

Everything is managed by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

The playbook targets `hosts: pihole`, runs with `become: true` (root), and pulls secrets from `../vars/secrets.yml`. Key variables defined inline:

| Variable | Value | Role |
|----------|-------|------|
| `pihole_ip` | `192.168.1.2` | This node |
| `family_apps_ip` | `192.168.1.10` | Family apps server |
| `ai_master_ip` | `192.168.1.102` | AI/ML master node |
| `tunnel_user` | `maynard` | SSH tunnel user |

### Task Flow (Execution Order)

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'`
5. **Deploy dnsmasq drop-ins** — Copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`
6. **Create directory structure** — `/opt/infra/{caddy,pxe}` with proper ownership
7. **Download Alpine Linux** — Boot files for PXE provisioning (referenced in truncated section)

A handler restarts `pihole-FTL` whenever dnsmasq configs change.

### Network Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                              │
                              ├─ Blocked domain → NXDOMAIN
                              ├─ Local .home entry → 192.168.1.2
                              └─ External → Cloudflare (1.1.1.1 / 1.0.0.1)

LAN Device → DHCP request → pihole-FTL (embedded dnsmasq)
                              │
                              ├─ RPi MAC → PXE boot path (TFTP /opt/infra/pxe)
                              └─ x86 BIOS/EFI → netboot.xyz from 192.168.1.2

External → ai-master:8090 ← autossh tunnel ← pihole (maynard@192.168.1.102)
```

### PXE Boot Integration with Netboot

The `lab-runner/tools/stage_netboot.py` script works in concert with this node's TFTP server. It stages Alpine Linux 3.24.4 diskless RAM netboot profiles for Raspberry Pi workers, placing `config.txt` and `cmdline.txt` into `/opt/infra/pxe/` and serving APK overlays via HTTP from the same host. The PXE infrastructure on this node is the boot gateway for provisioning new Raspberry Pi workers (like `pi4-worker-01` at 192.168.1.196).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:29 UTC.*
