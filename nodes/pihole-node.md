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

The playbook enables Pi-hole v6's loading of `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom dnsmasq drop-in files to extend DNS and DHCP behavior.

### 2. dnsmasq Drop-in Configurations

Two custom configuration files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf` — PXE Boot Server**

This file turns the Pi-hole node into a PXE boot server. It:

- Matches client architectures (BIOS, EFI x86_64) via DHCP option 93
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`)
- Enables TFTP serving from `/opt/infra/pxe`
- Serves **netboot.xyz** boot images (`netboot.xyz.kpxe` for BIOS, `netboot.xyz.efi` for EFI) to non-RPi clients
- Excludes Raspberry Pis from netboot.xyz (they use their own boot flow)

**`05-raphael-dns.conf` — Raphael DNS Entry**

A simple address override mapping `raphael.home` to `192.168.1.2`.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding port **8090** for the Raphael Web Runner. The tunnel runs under the `maynard` user account.

### 4. Caddy — Reverse Proxy

Caddy is configured as a reverse proxy with its data and config directories under `/opt/infra/caddy/`. It listens on port **80** and is managed via `caddy.service`.

### 5. PXE/TFTP Infrastructure

The directory `/opt/infra/pxe` serves as the TFTP root for network booting. The playbook downloads Alpine Linux netboot images into this directory.

---

## How It's Deployed & Wired Together

### Deployment Method

The entire node is provisioned via a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `piole` (defined in inventory)
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets:** loaded from `../vars/secrets.yml`
- **Key variables:** `pihole_ip`, `family_apps_ip` (`192.168.1.10`), `ai_master_ip` (`192.168.1.102`), `tunnel_user` (`maynard`)

### Playbook Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** in Pi-hole v6
3. **Configure upstream DNS** servers (Cloudflare)
4. **Configure local DNS host entries** (pihole.home, jellyfin.home, etc.)
5. **Deploy dnsmasq drop-in files** (PXE config, Raphael DNS)
6. **Create directory structure** under `/opt/infra/` (caddy, pxe)
7. **Download Alpine Linux netboot images** for PXE serving

### Service & Port Summary

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled |
| caddy | 80 | `caddy.service` | enabled |

### Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                            ├─ Blocked (ad/tracker domain)
                            └─ Forwarded → 1.1.1.1 / 1.0.0.1
                            
LAN Device → DHCP request → Pi-hole dnsmasq
                            └─ PXE boot → TFTP /opt/infra/pxe → netboot.xyz

Local HTTP → Caddy (:80) → reverse proxy → upstream services
Remote access → autossh tunnel (:8090) → ai-master (192.168.1.102)
```

### Roles Defined in Infrastructure Profile

Per `profile_infra.yaml`, the Pi-hole node has these defined and detected roles:

- **dns-sinkhole** — ad-blocking DNS resolver
- **reverse-proxy** — Caddy HTTP proxy
- **pxe-boot-server** — network boot via TFTP

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:44 AM EST.*
