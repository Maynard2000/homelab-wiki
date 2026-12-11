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

The playbook enables Pi-hole v6's `/etc/dnsmasq.d` integration so that custom dnsmasq drop-in files are loaded alongside Pi-hole's own configuration.

### 2. dnsmasq Drop-in Configurations

Two custom configuration files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE/TFTP Boot Server:
- Enables TFTP serving from `/opt/infra/pxe`
- Matches client architectures (BIOS, EFI x86_64) via DHCP option 93
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`) and excludes them from generic netboot
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients for flexible OS installation

**`05-raphael-dns.conf`** — Raphael DNS override:
- Resolves `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** maintains a persistent connection to `ai-master` (`192.168.1.102`), forwarding port **8090** for the Raphael Web Runner. The tunnel user is `maynard`.

### 4. Caddy — Reverse Proxy

Caddy runs on port **80** as a reverse proxy. Its configuration and data directories live under `/opt/infra/caddy/`, owned by user `maynard`.

### 5. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) provides container runtime capability.
- **Tailscale** provides mesh VPN access, allowing the node to be reached securely from outside the LAN.

---

## How It Is Deployed & Wired Together

### Deployment Method

The entire node is provisioned via a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `pihole`
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets:** loaded from `../vars/secrets.yml`

### Key Variables & Data Flow

| Variable | Value | Role |
|----------|-------|------|
| `pihole_ip` | `192.168.1.2` | Node's own IP |
| `family_apps_ip` | `192.168.1.10` | Family apps server |
| `ai_master_ip` | `192.168.1.102` | AI/ML master node |
| `tunnel_user` | `maynard` | SSH tunnel user |

### Directory Structure

```
/opt/infra/
├── caddy/
│   ├── data/
│   └── config/
└── pxe/
```

All directories are owned by `maynard:maynard` with mode `0755`.

### Service Registration (from `profile_infra.yaml`)

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled |
| `caddy` | 80 | `caddy.service` | enabled |

### Network Roles

The node fulfills three defined roles:
- **dns-sinkhole** — ad/tracker blocking DNS
- **reverse-proxy** — Caddy on port 80
- **pxe-boot-server** — TFTP/PXE boot file serving

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Translates domain names to IPs; Pi-hole intercepts all DNS queries on the LAN |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses; Pi-hole's dnsmasq handles this |
| **PXE** | Preboot Execution Environment | Boots machines over the network without local media; used for OS installs |
| **TFTP** | Trivial File Transfer Protocol | Lightweight file transfer used by PXE to deliver boot images |
| **UEFI** | Unified Extensible Firmware Interface | Modern firmware replacing BIOS; requires `.efi` boot files |
| **BIOS** | Basic Input/Output System | Legacy firmware; requires `.kpxe` boot files |
| **MAC** | Media Access Control | Hardware address used to identify devices for PXE matching |
| **SSH** | Secure Shell | Encrypted remote access; autossh maintains persistent tunnels |
| **VPN** | Virtual Private

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:42 AM EST.*
