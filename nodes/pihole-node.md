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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- Raspberry Pis are excluded from netboot.xyz and get their own boot path

**`05-raphael-dns.conf`** — Local DNS override:
- Maps `raphael.home` to `192.168.1.2` at the dnsmasq level

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` connects back to `ai-master` (192.168.1.102) on port **8090**, tunneling traffic for the Raphael Web Runner. The tunnel user is `maynard`. This allows external access to Raphael's web interface through the ai-master node.

### 4. Caddy Reverse Proxy (Directory Structure)

The playbook creates a full directory tree under `/opt/infra/caddy/` with `data/` and `config/` subdirectories, owned by user `maynard`. This prepares the node for Caddy as a reverse proxy, though the Caddyfile itself is not yet deployed in the current playbook.

### 5. PXE/TFTP Boot Infrastructure

The directory `/opt/infra/pxe` serves as the TFTP root. The playbook also downloads Alpine Linux 3.24.4 boot assets for Raspberry Pi diskless RAM netboot. The companion tool `stage_netboot.py` in `lab-runner` stages per-host Alpine profiles:

- TFTP root config: `/opt/infra/pxe/config.txt` and `cmdline.txt`
- HTTP overlay URL: `http://192.168.1.2:{port}/autoinstall/{host}/{host}.apkovl.tar.gz`
- SSH access provisioned with key injection and passwordless sudo

### 6. Docker & Tailscale

Docker and docker-compose are installed for containerized workloads. Tailscale provides mesh VPN connectivity, allowing the node to be reached securely from outside the local network.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `pihole` (192.168.1.2)
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets:** pulled from `../vars/secrets.yml`
- **Key variables:** `pihole_ip`, `family_apps_ip` (192.168.1.10), `ai_master_ip` (192.168.1.102), `tunnel_user` (maynard)

### Task Flow

| Step | Action | Mechanism |
|------|--------|-----------|
| 1 | Install packages | `apt`: autossh, docker.io, docker-compose, tailscale |
| 2 | Enable dnsmasq.d loading | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS | `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS hosts | `pihole-FTL --config dns.hosts` |
| 5 | Deploy dnsmasq drop-ins | Copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL` |
| 6 | Create directory structure | `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` owned by `maynard` |
| 7 | Download Alpine boot assets | Alpine Linux 3.24.4 for Pi netboot |

### Data Flow Summary

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                              │
                              ├─ Blocked (ad/tracker domain)
                              └─ Forwarded → 1.1.1.1 / 1.0.0.1
                              
LAN Device → DHCP request → pihole-FTL (dnsmasq)
                              │
                              ├─ RPi MAC → Alpine PXE boot via TFTP (/opt/infra/pxe)
                              └─ x86 BIOS/EFI → netboot.xyz via TFTP

External → ai-master:8090 → autossh tunnel → pihole:8090 → Raphael Web Runner
```

### Ports in Use

| Port | Service | Notes |
|------|---------|-------|
| 53 | DNS (Pi-hole FTL) | Primary DNS for the network |
| 67/68 | DHCP | Served by embedded dnsmasq |
| 69 | TFTP | PXE boot file serving |
| 8090 | Raphael tunnel | SSH tunnel endpoint to ai-master |

### Handler

The playbook defines a handler that restarts `pihole-FTL` when dnsmasq drop-in files change, ensuring DNS/DHCP/PXE configuration takes effect immediately after playbook runs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:02 PM EST.*
