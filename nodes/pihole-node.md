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
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`)
- Enables TFTP serving from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients
- Logs all DHCP activity

**`05-raphael-dns.conf`** — Additional DNS routing:
- Maps `raphael.home` to `192.168.1.2`

### 3. PXE/TFTP Boot Server

The node serves as a PXE boot server for provisioning new machines. The TFTP root is `/opt/infra/pxe`. A companion tool (`stage_netboot.py`) stages Alpine Linux 3.24.4 diskless RAM-boot profiles for Raspberry Pi nodes, delivering:

- TFTP root config files (`config.txt`, `cmdline.txt`)
- HTTP overlay at `http://<pihole>:<port>/autoinstall/<host>/<host>.apkovl.tar.gz`
- SSH key injection for passwordless access

### 4. Autossh Tunnel — Raphael Web Runner

A persistent SSH tunnel named `raphael-tunnel` forwards **port 8090** to the Raphael Web Runner on `ai-master` (192.168.1.102). The tunnel runs under the `maynard` user account and is maintained by `autossh`, which automatically reconnects on failure.

### 5. Caddy Reverse Proxy (Prepared)

Directory structure for a Caddy reverse proxy is created at `/opt/infra/caddy/` with separate `data` and `config` subdirectories, owned by `maynard`. This likely fronts the services listed in the DNS host entries.

---

## How It's Deployed & Wired Together

### Deployment Method

Everything is provisioned via **Ansible** using the playbook `homelab-iac/playbooks/pihole.yml`:

```
hosts: pihole
become: true
vars_files: ../vars/secrets.yml
```

The playbook runs with root privileges and pulls secrets from a shared vars file.

### Data Flow Architecture

```
[LAN Devices]
     │
     ├── DNS queries ──► Pi-hole (192.168.1.2:53)
     │                         │
     │                         ├── Blocked (ads/trackers)
     │                         └── Forwarded ──► 1.1.1.1 / 1.0.0.1
     │
     ├── DHCP requests ──► dnsmasq (Pi-hole FTL)
     │                         │
     │                         └── PXE boot ──► TFTP /opt/infra/pxe
     │
     └── HTTP/HTTPS ──► Caddy reverse proxy (port 80/443)
                              │
                              ├── jellyfin.home ──► local service
                              ├── immich.home ──► local service
                              ├── raphael.home ──► tunnel :8090 ──► ai-master
                              └── wiki.home ──► local service

[Pi-hole Node] ──autossh──► ai-master (192.168.1.102:8090)
[Pi-hole Node] ──tailscale──► Tailnet (mesh VPN)
```

### Key Ports & Paths

| Service | Port/Path | Notes |
|---------|-----------|-------|
| DNS (Pi-hole) | 53/udp, 53/tcp | Primary DNS for the network |
| DHCP | 67/udp | Served by dnsmasq within FTL |
| TFTP | 69/udp | PXE boot files from `/opt/infra/pxe` |
| SSH Tunnel | 8090 | Forwarded to ai-master Raphael runner |
| dnsmasq configs | `/etc/dnsmasq.d/` | Drop-in files, mode 0644 |
| Infra root | `/opt/infra/` | Owned by `maynard` |
| Caddy | `/opt/infra/caddy/` | Reverse proxy config & data |

### Notification & Restart Flow

When dnsmasq drop-in files are updated, the playbook triggers a handler: **Restart pihole-FTL**. This ensures DNS/DHCP/PXE config changes take effect immediately without manual intervention.

### Installed Packages

The playbook installs via `apt`:
- `autossh` — tunnel maintenance
- `docker.io` + `docker-compose` — container workloads
- `tailscale` — VPN mesh membership

---

## Summary

The Pi-hole node is the homelab's network brain: it resolves all DNS, assigns IPs via DHCP, serves PXE boot images for new node provisioning, tunnels traffic to the AI master, and hosts reverse-proxy infrastructure for internal `.home` services — all on a single Raspberry Pi 4 at 192.168.1.2.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:53 UTC.*
