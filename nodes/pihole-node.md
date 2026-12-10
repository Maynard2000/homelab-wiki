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

- **Systemd unit:** `pihole-FTL.service` on port **53** (TCP/UDP), state: enabled and running.
- Pi-hole v6 is configured to load drop-in configs from `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### 2. dnsmasq Drop-in Configs — DHCP & PXE Boot

Two custom dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP serving and PXE boot support:
  - Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests.
  - Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and excludes them from netboot.xyz.
  - Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
  - TFTP root is `/opt/infra/pxe`; PXE prompt set to "Raspberry Pi Boot".
  - DHCP logging enabled.

- **`05-raphael-dns.conf`** — Adds a local DNS override:
  - `address=/raphael.home/192.168.1.2`

### 3. autossh — SSH Tunnel to ai-master

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`):

- **Local port:** 8090
- **Tunnel user:** `maynard`
- **Purpose:** Provides access to the Raphael Web Runner service hosted on `ai-master`.

### 4. Caddy — Reverse Proxy

Caddy is installed and running on port **80** (`caddy.service`). The directory structure is provisioned at:

- `/opt/infra/caddy/` — root
- `/opt/infra/caddy/data/` — certificate and runtime data
- `/opt/infra/caddy/config/` — Caddyfile and config

All owned by user `maynard`.

### 5. PXE/TFTP Infrastructure

The `/opt/infra/pxe` directory serves as the TFTP root for network booting. The playbook downloads Alpine Linux netboot assets into this path.

### 6. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) is installed for containerized workloads.
- **Tailscale** provides mesh VPN access, allowing remote reachability without port forwarding.

---

## How It Is Deployed & Wired Together

### Deployment Method

The node is managed entirely through the Ansible playbook `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Ports & Data Flows

| Service | Port | Protocol |
|---------|------|----------|
| Pi-hole FTL (DNS) | 53 | TCP/UDP |
| Caddy (HTTP) | 80 | TCP |
| Raphael tunnel | 8090 | TCP |
| TFTP (PXE) | 69 | UDP |

### Directory Layout

- `/opt/infra/` — base infra directory (owner: `maynard`)
- `/opt/infra/caddy/` — reverse proxy config and data
- `/opt/infra/pxe/` — PXE/TFTP boot files

### Network Roles (from `profile_infra.yaml`)

- **Defined roles:** dns-sinkhole, reverse-proxy, pxe-boot-server
- **Detected roles:** dns-sinkhole, reverse-proxy, pxe-boot-server
- **Services running:** `pihole-FTL` (port 53), `caddy` (port 80)

### Recent Changes

Recent commits have focused on tooling and telemetry rather than Pi-hole service changes: renaming `pi4-worker-01` to `worker-01` in inventory, adding a `reset_sandbox` tool for immutable overlayroot resets, and wiring a 180s background hang-watchdog into task heartbeats.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:27 PM EST.*
