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

The playbook enables Pi-hole v6's integration with `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom dnsmasq drop-in files to extend DNS and DHCP behavior.

### 2. dnsmasq Drop-in Configurations

Two custom configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures PXE boot support. It matches client architectures (BIOS, EFI x86_64), identifies Raspberry Pi devices by MAC prefix, enables TFTP serving from `/opt/infra/pxe`, and directs non-Pi clients to `netboot.xyz.kpxe` or `netboot.xyz.efi` boot images hosted on the Pi-hole node.
- **`05-raphael-dns.conf`** — Adds a DNS address entry mapping `raphael.home` to `192.168.1.2`.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). The tunnel user is `maynard`. This allows the Pi-hole node to act as a stable entry point for reaching the AI/ML services running on the master node.

### 4. Caddy — Reverse Proxy

Caddy runs as a reverse proxy on port **80** (systemd unit: `caddy.service`, state: enabled). Its configuration and data directories live under `/opt/infra/caddy/`, owned by user `maynard`.

### 5. PXE/TFTP Boot Server

The TFTP root is `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images to support bare-metal provisioning of new nodes on the network.

### 6. Docker & Tailscale

Docker (`docker.io` + `docker-compose`) and Tailscale are installed as packages, providing container runtime capability and mesh VPN access respectively.

---

## How It Is Deployed & Wired Together

### Deployment Method

The entire node is provisioned via the Ansible playbook `homelab-iac/playbooks/pihole.yml`, which targets `hosts: pihole` with `become: true` (root privileges). It loads secrets from `../vars/secrets.yml` and uses the following key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Key Ports & Services

| Service | Port | Systemd Unit |
|---------|------|--------------|
| Pi-hole FTL (DNS/DHCP) | 53 | `pihole-FTL.service` |
| Caddy (HTTP proxy) | 80 | `caddy.service` |
| Raphael tunnel | 8090 | autossh (managed) |
| TFTP (PXE boot) | 69 | via dnsmasq |

### Data Flow

1. **DNS queries** from LAN devices → Pi-hole FTL (port 53) → blocked or forwarded to Cloudflare upstreams.
2. **DHCP/PXE requests** → dnsmasq matches client architecture/MAC → serves TFTP boot files from `/opt/infra/pxe`.
3. **HTTP requests** → Caddy (port 80) reverse-proxies to appropriate backend services.
4. **SSH tunnel** → autossh maintains persistent connection to `ai-master` (`192.168.1.102`), forwarding port 8090 for Raphael access.

### Directory Structure

- `/opt/infra/` — Base directory (owner: `maynard`)
- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/caddy/config/` — Caddy configuration files
- `/opt/infra/pxe/` — PXE/TFTP boot images

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Translates domain names (e.g., `wiki.home`) to IP addresses. Pi-hole is the homelab's DNS server. |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses to devices joining the network. |
| **PXE** | Preboot Execution Environment | Allows machines to boot from the network without a local OS — used for provisioning new nodes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:11 AM EST.*
