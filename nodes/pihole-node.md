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

- **Systemd unit:** `pihole-FTL.service` on port **53** (TCP/UDP)
- Pi-hole v6 is configured to load drop-in configs from `/etc/dnsmasq.d/` via `pihole-FTL --config misc.etc_dnsmasq_d true`

### 2. dnsmasq Drop-in Configs — DHCP & PXE Boot

Two custom dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE/TFTP boot server:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and excludes them from generic PXE boot
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- TFTP root is `/opt/infra/pxe`; TFTP is enabled with DHCP logging

**`05-raphael-dns.conf`** — Additional DNS routing:
- Routes `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner. The tunnel runs under the `maynard` user account.

### 4. Caddy — Reverse Proxy

Caddy is installed and enabled as a systemd service on port **80**. Its configuration and data directories are provisioned at:

- `/opt/infra/caddy/` — root
- `/opt/infra/caddy/config/` — Caddyfile and TLS config
- `/opt/infra/caddy/data/` — certificate and runtime data

### 5. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) is installed for containerized workloads.
- **Tailscale** provides mesh VPN access, allowing remote reachability without port forwarding.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed declaratively via the Ansible playbook **`homelab-iac/playbooks/pihole.yml`**, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Ports & Data Flows

| Service | Port | Protocol |
|---------|------|----------|
| Pi-hole FTL (DNS) | 53 | TCP/UDP |
| Caddy (HTTP) | 80 | TCP |
| Raphael tunnel | 8090 | TCP (SSH fwd) |
| TFTP (PXE boot) | 69 | UDP |

### Directory Layout

- `/opt/infra/` — owned by `maynard:maynard`
  - `caddy/` — reverse proxy config and data
  - `pxe/` — TFTP boot file root

### Playbook Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** in Pi-hole v6 FTL config
3. **Set upstream DNS** servers to Cloudflare
4. **Set local DNS host entries** for `.home` domains
5. **Deploy dnsmasq drop-ins** (`02-pxe.conf`, `05-raphael-dns.conf`) → triggers `Restart pihole-FTL` handler
6. **Create `/opt/infra` directory tree** for Caddy and PXE
7. **Download Alpine Linux** netboot assets for PXE provisioning

### Role Summary (from `profile_infra.yaml`)

| Role | Status |
|------|--------|
| DNS sinkhole | Defined & detected |
| Reverse proxy | Defined & detected |
| PXE boot server | Defined & detected |

The node is provisioned declaratively via PXE/IaC and serves as the active infra/PXE role node for the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:13 AM EST.*
