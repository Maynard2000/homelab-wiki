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
- Raspberry Pis get a separate boot path via `pxe-service=0`

**`05-raphael-dns.conf`** — Local DNS override:
- Maps `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnels

The playbook configures an autossh tunnel named `raphael-tunnel` that forwards port **8090** to the Raphael Web Runner on `ai-master` (192.168.1.102), connecting as user `maynard`. This makes the Raphael service reachable through the Pi-hole node.

### 4. Directory Structure

The playbook creates the following layout under `/opt/infra/`, all owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/` | Root infrastructure directory |
| `/opt/infra/caddy/` | Caddy reverse proxy root |
| `/opt/infra/caddy/data/` | Caddy certificate/data storage |
| `/opt/infra/caddy/config/` | Caddy configuration |
| `/opt/infra/pxe/` | TFTP boot file root |

### 5. PXE Netboot Integration with Alpine Linux

The `stage_netboot.py` tool in the lab-runner stages Alpine Linux 3.24.4 diskless RAM netboot profiles for Raspberry Pi workers. It places `config.txt` and `cmdline.txt` into `/opt/infra/pxe/` on this node, and serves an APK overlay via HTTP from the same host. The workflow: power on a Pi with network boot → wait ~60s for Alpine RAM boot → the node is ready for discovery.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `pihole` (192.168.1.2)
- **Privilege escalation:** `become: true`
- **Secrets:** pulled from `../vars/secrets.yml`
- **Key variables:** `pihole_ip`, `family_apps_ip` (192.168.1.10), `ai_master_ip` (192.168.1.102), `tunnel_user` (maynard)

### Task Flow (in order)

| # | Task | Mechanism |
|---|------|-----------|
| 1 | Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) | `apt` with cache refresh |
| 2 | Enable Pi-hole v6 to load `/etc/dnsmasq.d/` | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS servers | `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS host entries | `pihole-FTL --config dns.hosts` |
| 5 | Deploy dnsmasq drop-in files | `ansible.builtin.copy` → `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL` |
| 6 | Create `/opt/infra` directory tree | `ansible.builtin.file` loop |

### Network Data Flow

```
LAN Device
    │
    ▼ (DNS query)
Pi-hole (192.168.1.2:53)
    │
    ├──► Blocked (ad/tracker domain)
    │
    └──► Forwarded to 1.1.1.1 / 1.0.0.1
              │
              ▼ (response cached)
         Returned to client

DHCP Request
    │
    ▼
pihole-FTL (dnsmasq embedded)
    │
    ├──► Standard lease assignment
    ├──► BIOS/UEFI clients → netboot.xyz via TFTP (:69)
    └──► Raspberry Pi clients → Alpine netboot via TFTP + HTTP overlay

SSH Tunnel
    │
    ▼
autossh: local :8090 ──► ai-master (192.168.1.102) :8090
```

### Key Ports in Use

| Port | Service | Notes |
|------|---------|-------|
| 53 | DNS (pihole-FTL) | TCP + UDP |
| 67 | DHCP | UDP |
| 69 | TFTP | PXE boot files |
| 8090 | Raphael tunnel | Forwarded to ai-master |

---

## Summary

The Pi-hole Node is the homelab's network brain: it resolves all DNS, blocks ads, hands out DHCP leases, serves PXE boot images for bare-metal provisioning, and maintains an SSH tunnel to expose the Raphael web runner. All configuration is declarative via Ansible, with dnsmasq drop-ins handling the PXE logic and Pi-hole's FTL binary managing DNS resolution and filtering.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:40 PM EST.*
