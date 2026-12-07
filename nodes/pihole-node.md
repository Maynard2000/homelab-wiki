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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- Raspberry Pis get a separate boot prompt ("Raspberry Pi Boot")

**`05-raphael-dns.conf`** — Local DNS override:
- Maps `raphael.home` → `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner service running on `ai-master` (192.168.1.102). The tunnel authenticates as user `maynard` and is kept alive automatically by autossh.

### 4. Directory Structure

The playbook creates the following layout under `/opt/infra/`, owned by user `maynard`:

```
/opt/infra/
├── caddy/
│   ├── data/
│   └── config/
└── pxe/
```

The Caddy directories are prepared for a reverse proxy configuration (Caddy serves as a web server / reverse proxy). The PXE directory serves as the TFTP root for network booting.

### 5. Alpine Linux Netboot Staging

The playbook downloads Alpine Linux 3.24.4 for diskless RAM netboot of Raspberry Pi nodes. The `stage_netboot.py` tool in `lab-runner/tools/` generates per-host boot profiles:

- TFTP root config files (`config.txt`, `cmdline.txt`) placed at `/opt/infra/pxe/`
- HTTP overlay served at `http://<pihole>:<port>/autoinstall/<host>/<host>.apkovl.tar.gz`
- SSH key injection with passwordless sudo for the provisioned node
- Boot completes in ~60 seconds for Alpine RAM boot + apk package install

---

## How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `pihole.yml` targets `hosts: pihole` with `become: true` (root). It loads secrets from `../vars/secrets.yml` and executes these tasks in order:

| # | Task | Mechanism |
|---|------|-----------|
| 1 | Install packages | `apt`: autossh, docker.io, docker-compose, tailscale |
| 2 | Enable dnsmasq.d loading | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS | `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS hosts | `pihole-FTL --config dns.hosts` |
| 5 | Deploy dnsmasq drop-ins | `ansible.builtin.copy` → `/etc/dnsmasq.d/` |
| 6 | Create directory tree | `ansible.builtin.file` → `/opt/infra/...` |
| 7 | Download Alpine Linux | (truncated in source) |

A handler **restarts `pihole-FTL`** whenever dnsmasq drop-in files change.

### Network Data Flow

```
LAN Device
    │
    ▼  DNS query (port 53)
┌─────────────────────────────┐
│  Pi-hole (192.168.1.2)     │
│  ┌───────────────────────┐  │
│  │ pihole-FTL            │  │
│  │  • Ad-block filter    │  │
│  │  • Local DNS hosts    │  │
│  │  • Upstream: 1.1.1.1  │  │
│  └───────────────────────┘  │
│  ┌───────────────────────┐  │
│  │ dnsmasq (embedded)    │  │
│  │  • DHCP assignments   │  │
│  │  • TFTP (port 69)     │  │
│  │  • PXE boot serving   │  │
│  └───────────────────────┘  │
│  ┌───────────────────────┐  │
│  │ autossh               │  │
│  │  • :8090 → ai-master  │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
    │
    ▼  SSH tunnel (port 8090)
ai-master (192.168.1.102)
  └── Raphael Web Runner
```

### Key Ports

| Port | Service | Direction |
|------|---------|-----------|
| 53 | DNS (Pi-hole/dnsmasq) | Inbound from LAN |
| 67 | DHCP | Inbound from LAN |
| 69 | TFTP (PXE boot) | Inbound from LAN |
| 8090 | Raphael tunnel | Outbound to ai-master |

### PXE Boot Flow for New Nodes

1. A new Raspberry Pi powers on with network boot enabled.
2. DHCP request hits Pi-hole's dnsmasq, which matches the Pi's MAC prefix and assigns the "Raspberry Pi Boot" PXE service.
3. The Pi fetches `config.txt` and `cmdline.txt` via TFTP from `/opt/infra/pxe/`.
4. Alpine Linux 3.24.4 loads into RAM; an HTTP overlay (`autoinstall/<host>.apkovl.tar.gz`) provides per-node configuration.
5. SSH key is injected, passwordless sudo enabled — node is ready for discovery by Raphael.

---

## Summary

The Pi-hole Node is the homelab's network brain: it resolves all DNS, blocks ads, hands out IP addresses, and bootstraps new hardware over the network. The autossh tunnel bridges it to `ai-master` for the Raphael web interface, while the prepared Caddy directory structure indicates a reverse proxy layer is staged for serving `.home` domains. Everything is declaratively managed through a single Ansible playbook with idempotent configuration commands.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:54 PM EST.*
