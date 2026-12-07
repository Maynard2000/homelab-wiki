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
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP serving from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Raspberry Pis get a separate boot path via `pxe-service=0`

**`05-raphael-dns.conf`** — Local DNS override:
- Resolves `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent connection to `ai-master` (192.168.1.102) on port **8090**, connecting as user `maynard`. This exposes the Raphael Web Runner service running on ai-master through the Pi-hole node.

### 4. Caddy Reverse Proxy (Directory Structure)

The playbook creates the directory tree at `/opt/infra/caddy/` with `data/` and `config/` subdirectories, owned by user `maynard`. This prepares the filesystem for Caddy reverse proxy configuration (the Caddyfile itself is not yet deployed via this playbook).

### 5. PXE/TFTP Infrastructure

The directory `/opt/infra/pxe` serves as the TFTP root. The playbook also downloads Alpine Linux 3.24.4 boot assets into this path. The `stage_netboot.py` tool in `lab-runner/tools/` leverages this infrastructure to perform hands-free Alpine diskless RAM netboot for Raspberry Pi workers — serving `config.txt`, `cmdline.txt` via TFTP and an `apkovl.tar.gz` overlay via HTTP.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

- **Target host:** `pihole` (192.168.1.2)
- **Privilege escalation:** `become: true` (runs as root)
- **Secrets:** pulled from `../vars/secrets.yml`

### Task Flow (Ordered)

| # | Task | Mechanism |
|---|------|-----------|
| 1 | Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) | `apt` module |
| 2 | Enable Pi-hole FTL to load `/etc/dnsmasq.d/` | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS servers | `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS host entries | `pihole-FTL --config dns.hosts` |
| 5 | Deploy dnsmasq drop-in files | `copy` → `/etc/dnsmasq.d/` (notifies handler to restart `pihole-FTL`) |
| 6 | Create `/opt/infra` directory tree | `file` module (state: directory) |
| 7 | Download Alpine Linux boot assets | (truncated in source) |

### Network & Port Map

| Service | Port | Direction | Notes |
|---------|------|-----------|-------|
| DNS (Pi-hole FTL) | 53 | Inbound (LAN) | All clients point here |
| DHCP | 67/udp | Inbound (LAN) | Serves leases + PXE options |
| TFTP | 69/udp | Inbound (LAN) | PXE boot files from `/opt/infra/pxe` |
| SSH tunnel (autossh) | 8090 | Outbound → ai-master | Tunnels Raphael Web Runner |
| Tailscale | (mesh) | Bidirectional | VPN overlay |

### Data Flow Summary

```
LAN Client DNS query
  → Pi-hole FTL (port 53)
    → Block if ad/tracker domain
    → Forward to 1.1.1.1 / 1.0.0.1 if clean
    → Return local .home entries from dns.hosts config

LAN Client DHCP request
  → pihole-FTL (embedded dnsmasq)
    → Assign IP lease
    → Match client-arch / MAC prefix
    → Deliver PXE boot filename (netboot.xyz or Pi-specific)

PXE Boot (new node)
  → TFTP from /opt/infra/pxe (config.txt, cmdline.txt)
  → HTTP overlay from PXE_HOST (apkovl.tar.gz)
  → Alpine 3.24.4 RAM boot → SSH key injection → node ready

Raphael Web Access
  → Client hits raphael.home:8090
  → Resolves to 192.168.1.2
  → autossh tunnel forwards to ai-master (192.168.1.102)
```

### Key Variables (from playbook)

| Variable | Value | Purpose |
|----------|-------|---------|
| `pihole_ip` | `192.168.1.2` | This node |
| `family_apps_ip` | `192.168.1.10` | Family apps server |
| `ai_master_ip` | `192.168.1.102` | AI/tunnel target |
| `tunnel_user` | `maynard` | SSH user for tunnels & file ownership |

---

## Summary

The Pi-hole Node is the homelab's network brain — it resolves names, blocks ads, hands out IP addresses, and boots new machines over the network. The autossh tunnel bridges it to ai-master for web service access, while the prepared Caddy and PXE directories lay groundwork for future reverse-proxy and bare-metal provisioning workflows. All configuration is declarative, idempotent, and reproducible from a single Ansible playbook run.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:21 AM EST.*
