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

Pi-hole v6 is configured via `pihole-FTL --config` commands. The playbook enables loading of `/etc/dnsmasq.d` drop-in files (`misc.etc_dnsmasq_d true`), allowing custom dnsmasq configuration fragments to extend Pi-hole's behavior.

### 2. dnsmasq Drop-in Configs — PXE Boot & DNS Overrides

Two custom dnsmasq configuration files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf` — PXE/TFTP Boot Server**

- Matches client architectures: BIOS (arch 0), EFI x86_64 (arch 7 & 9)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and excludes them from netboot.xyz
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients
- Logs DHCP activity

**`05-raphael-dns.conf` — Raphael DNS Override**

- Routes `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

A single tunnel named **`raphael-tunnel`** is configured:

- **Purpose:** SSH tunnel to the Raphael Web Runner on `ai-master` (`192.168.1.102`)
- **Port:** `8090`
- **Tunnel user:** `maynard`
- **Description:** Provides access to the Raphael web runner service from the Pi-hole node

### 4. Docker & Docker Compose

Installed via `apt` (`docker.io`, `docker-compose`). Provides container runtime capability for additional services on the node.

### 5. Tailscale

Installed via `apt`. Provides mesh VPN connectivity, allowing the Pi-hole node to participate in a zero-config WireGuard-based private network for remote access.

### 6. Caddy Reverse Proxy (Directory Structure)

The playbook creates the following directory tree owned by user `maynard`:

- `/opt/infra/` — base infrastructure directory
- `/opt/infra/caddy/` — Caddy root
- `/opt/infra/caddy/data/` — Caddy data storage
- `/opt/infra/caddy/config/` — Caddy configuration

### 7. PXE/TFTP Infrastructure

The directory `/opt/infra/pxe` serves as the TFTP root for network booting. The playbook downloads Alpine Linux netboot files into this location.

---

## How It Is Deployed & Wired Together

### Deployment Method

The entire node is provisioned via a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `piole` (`192.168.1.2`)
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets:** pulled from `../vars/secrets.yml`

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `192.168.1.102` |
| `family_apps_ip` | `192.168.1.10` |
| `tunnel_user` | `maynard` |

### Data Flow Summary

1. **DNS queries** from LAN devices → Pi-hole FTL (port 53) → blocked or forwarded to Cloudflare (`1.1.1.1` / `1.0.0.1`)
2. **DHCP requests** → dnsmasq (via FTL) → IP assignment + PXE boot file delivery for non-RPi clients
3. **TFTP requests** → `/opt/infra/pxe` → netboot.xyz kernel/EFI images
4. **SSH tunnel** → autossh maintains persistent connection to `ai-master` (`192.168.1.102`) on port `8090` for Raphael Web Runner access
5. **VPN traffic** → Tailscale mesh network for remote/encrypted access

### Playbook Task Flow

1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Configure local DNS host entries
5. Deploy custom dnsmasq drop-in files (PXE, Raphael DNS)
6. Create `/opt/infra` directory structure
7. Download Alpine Linux netboot files for PXE

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:05 PM EST.*
