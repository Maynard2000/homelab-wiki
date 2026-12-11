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

The playbook enables Pi-hole v6's integration with `/etc/dnsmasq.d/` so that custom dnsmasq drop-in files are loaded automatically.

### 2. dnsmasq — DHCP & PXE Boot Server

Pi-hole's FTL engine embeds dnsmasq, which the playbook extends with two custom drop-in configs:

- **`02-pxe.conf`** — Configures PXE/TFTP boot serving:
  - Enables TFTP with root at `/opt/infra/pxe`
  - Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7/9) boot requests
  - Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`) and excludes them from generic PXE boot
  - Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from the Pi-hole IP for non-Pi clients
- **`05-raphael-dns.conf`** — Adds a DNS address override mapping `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner service. The tunnel user is `maynard`.

### 4. Caddy — Reverse Proxy

Caddy runs on port **80** as a systemd service (`caddy.service`). The playbook provisions its directory structure:

- `/opt/infra/caddy/` — base directory
- `/opt/infra/caddy/data/` — Caddy data store
- `/opt/infra/caddy/config/` — Caddy configuration

All directories are owned by user `maynard`.

### 5. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) is installed for containerized workloads.
- **Tailscale** provides mesh VPN access, allowing the node to be reached remotely without port forwarding.

---

## How It's Deployed & Wired Together

### Deployment

The entire node is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `piole` (defined in inventory)
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets:** loaded from `../vars/secrets.yml`
- **Key variables:** `pihole_ip`, `family_apps_ip` (`192.168.1.10`), `ai_master_ip` (`192.168.1.102`), `tunnel_user` (`maynard`)

### Data Flow

1. **DNS queries** from all LAN devices → Pi-hole FTL (port 53) → blocked or forwarded to Cloudflare upstreams
2. **DHCP requests** → dnsmasq (embedded in FTL) assigns IPs and serves PXE boot files via TFTP
3. **HTTP requests** to `.home` domains → Caddy (port 80) reverse-proxies to appropriate backends
4. **SSH tunnel** → autossh maintains port 8090 forward to `ai-master` for Raphael access

### Systemd Units

| Service | Unit | Port | State |
|---------|------|------|-------|
| Pi-hole FTL | `pihole-FTL.service` | 53 | enabled |
| Caddy | `caddy.service` | 80 | enabled |

### Directory Layout

- `/opt/infra/` — root infrastructure directory (owned by `maynard`)
- `/opt/infra/caddy/` — Caddy reverse proxy config and data
- `/opt/infra/pxe/` — PXE/TFTP boot files served to the network

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Translates domain names (e.g., `wiki.home`) to IP addresses. Pi-hole intercepts all DNS queries on the network. |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses to devices joining the network. Handled by dnsmasq on this node. |
| **PXE** | Preboot Execution Environment | Allows machines to boot over the network without a local OS. This node serves PXE boot files via TFTP. |
| **TFTP** | Trivial File Transfer Protocol | Lightweight file transfer used by PXE clients to download boot images. Served from `/opt/infra/pxe`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:59 PM EST.*
