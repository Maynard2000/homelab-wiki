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

The playbook enables Pi-hole v6's `/etc/dnsmasq.d` integration via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom dnsmasq drop-in files to extend DNS and DHCP behavior.

### 2. dnsmasq Drop-in Configurations

Two custom configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures DHCP matching for BIOS and EFI x86_64 clients, identifies Raspberry Pi devices by MAC address prefix, and enables TFTP boot serving from `/opt/infra/pxe`. Non-Pi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) as their boot image.
- **`05-raphael-dns.conf`** — Adds a DNS address override so `raphael.home` resolves to `192.168.1.2`.

### 3. PXE/TFTP Boot Server

The node serves network boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images to support bare-metal provisioning. The directory is owned by user `maynard`.

### 4. Caddy Reverse Proxy

Caddy runs as a systemd service (`caddy.service`) on port **80**. Its configuration and data directories live under `/opt/infra/caddy/`. It provides HTTP reverse-proxying for services on the network.

### 5. autossh — SSH Tunnel to `ai-master`

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner service. The tunnel user is `maynard`.

### 6. Docker & Tailscale

Docker (`docker.io`) and `docker-compose` are installed for containerized workloads. Tailscale provides zero-config mesh VPN access, allowing the node to be reached securely from outside the LAN.

---

## How It Is Deployed & Wired Together

### Deployment Method

The entire node is configured via the Ansible playbook **`pihole.yml`**, which targets `hosts: pihole` with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Key Ports & Services

| Service | Port | Systemd Unit |
|---------|------|--------------|
| Pi-hole FTL (DNS/DHCP) | 53 | `pihole-FTL.service` |
| Caddy (HTTP) | 80 | `caddy.service` |
| Raphael tunnel | 8090 | autossh (managed) |

### Data Flow

1. **DNS queries** from LAN devices → Pi-hole FTL (port 53) → upstream Cloudflare if not blocked.
2. **DHCP requests** → dnsmasq (embedded in FTL) → assigns IPs, serves PXE boot tags.
3. **PXE boot** → client requests TFTP → files served from `/opt/infra/pxe`.
4. **HTTP requests** → Caddy (port 80) → reverse-proxies to appropriate backend.
5. **Raphael access** → local port 8090 → autossh tunnel → `ai-master` (`192.168.1.102`).

### Directory Structure

- `/opt/infra/` — base directory (owner: `maynard`)
- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/pxe/` — PXE/TFTP boot files
- `/etc/dnsmasq.d/` — custom dnsmasq drop-ins

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Translates domain names to IPs; Pi-hole intercepts all DNS to block ads |
| **DHCP** | Dynamic Host Configuration Protocol | Auto-assigns IP addresses to devices joining the network |
| **PXE** | Preboot Execution Environment | Boots machines over the network without local OS — used for provisioning |
| **TFTP** | Trivial File Transfer Protocol | Lightweight protocol used by PXE to transfer boot images |
| **FTL** | Fast Telemetry Layer | Pi-hole v6's core engine handling DNS, DHCP, and blocking |
| **SSH** | Secure Shell | Encrypted remote access; autossh keeps tunnels alive automatically |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh so nodes are reachable remotely |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire node config in version-controlled YAML |
| **EFI** | Extensible Firmware Interface | Modern boot firmware standard; EFI clients get a different boot file |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:45 PM EST.*
