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

The playbook enables Pi-hole v6's integration with `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom dnsmasq drop-in files to extend DNS and DHCP behaviour.

### 2. dnsmasq Drop-in Configurations

Two custom configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures DHCP matching for BIOS and EFI x86_64 clients, identifies Raspberry Pi devices by MAC prefix, and enables TFTP boot serving from `/opt/infra/pxe`. Non-Pi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) as their boot image.
- **`05-raphael-dns.conf`** — Adds a DNS address override so `raphael.home` resolves to `192.168.1.2`.

### 3. PXE/TFTP Boot Server

The node serves network boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images and configures dnsmasq to hand out PXE boot instructions. This allows bare-metal machines on the LAN to boot an OS over the network without physical media.

### 4. Caddy Reverse Proxy

Caddy runs on port **80** as a systemd service (`caddy.service`). Its configuration and data directories live under `/opt/infra/caddy/`. It acts as a reverse proxy, routing HTTP traffic to internal services by hostname.

### 5. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). The tunnel user is `maynard`. This makes the Raphael AI assistant accessible from the LAN through the Pi-hole node.

### 6. Docker & Tailscale

Docker and docker-compose are installed for containerised workloads. Tailscale provides mesh VPN connectivity, allowing the node to be reached securely from outside the local network.

---

## How It Is Deployed & Wired Together

### Deployment Method

The entire node is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `piole` (inventory group)
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets:** loaded from `../vars/secrets.yml`
- **Key variables:** `pihole_ip`, `family_apps_ip` (`192.168.1.10`), `ai_master_ip` (`192.168.1.102`), `tunnel_user` (`maynard`)

### Port & Service Map

| Service | Port | Systemd Unit |
|---------|------|--------------|
| Pi-hole FTL (DNS) | 53 | `pihole-FTL.service` |
| Caddy (HTTP) | 80 | `caddy.service` |
| Raphael tunnel | 8090 | autossh (managed) |
| TFTP (PXE boot) | 69 | via dnsmasq |

### Data Flow

1. **DNS queries** from LAN devices → Pi-hole FTL (port 53) → blocked or forwarded to Cloudflare upstreams.
2. **HTTP requests** to `*.home` domains → Caddy (port 80) → reverse-proxied to internal services.
3. **PXE boot requests** → dnsmasq assigns IP + boot file → TFTP serves from `/opt/infra/pxe`.
4. **Raphael access** → LAN device hits port 8090 → autossh tunnel → `ai-master` (`192.168.1.102`).

### Directory Structure

- `/opt/infra/` — root of all custom infrastructure (owned by `maynard`)
- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/pxe/` — PXE boot files (netboot.xyz images, Alpine Linux)
- `/etc/dnsmasq.d/` — custom dnsmasq drop-ins

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole intercepts all DNS queries on the network. |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses to devices joining the network. Configured via dnsmasq on this node. |
| **PXE** | Preboot Execution Environment | Allows machines to boot an OS over the network without a local disk or USB. The Pi

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:59 AM EST.*
