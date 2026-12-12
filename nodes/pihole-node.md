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

The playbook enables Pi-hole v6's `/etc/dnsmasq.d` integration via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom dnsmasq drop-in files to extend DNS and DHCP behaviour.

### 2. dnsmasq Drop-in Configurations

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf` — PXE Boot Server**

This configures dnsmasq to serve network boot files via TFTP. It:
- Matches client architectures (BIOS, EFI x86_64) via DHCP option 93
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients
- Provides a "Raspberry Pi Boot" PXE prompt for Pi hardware

**`05-raphael-dns.conf` — Raphael DNS Entry**

A simple address mapping: `address=/raphael.home/192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner service. The tunnel user is `maynard`.

### 4. Caddy — Reverse Proxy

Caddy runs as a systemd service (`caddy.service`) on port **80**. Its configuration and data directories live under `/opt/infra/caddy/`, owned by user `maynard`.

### 5. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) provides container runtime capability.
- **Tailscale** provides mesh VPN access, allowing the node to be reached securely from outside the LAN.

---

## Deployment & Wiring

### Ansible Playbook Flow

The playbook `homelab-iac/playbooks/pihole.yml` runs with `become: true` (root privileges) and targets `hosts: pihole`. It loads secrets from `../vars/secrets.yml` and executes these key tasks in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — Five `.home` domain entries via `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers handler to restart `pihole-FTL`
6. **Create directory structure** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` owned by `maynard`
7. **Download boot images** — Alpine Linux netboot files for PXE serving

### Key Ports & Services

| Service | Port | Systemd Unit |
|---------|------|--------------|
| Pi-hole FTL (DNS/DHCP) | 53 | `pihole-FTL.service` |
| Caddy (HTTP) | 80 | `caddy.service` |
| Raphael tunnel | 8090 | autossh (managed) |

### Data Flow Summary

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
  ├─ Blocked? → sinkhole response
  └─ Allowed? → forward to 1.1.1.1 / 1.0.0.1

LAN Device → DHCP request → dnsmasq (Pi-hole FTL)
  ├─ Normal host → IP lease
  └─ PXE client → netboot.xyz boot file via TFTP

External → Tailscale → pihole node
Local:8090 → autossh → ai-master:8090 (Raphael Web Runner)
```

### Infrastructure Roles (from `profile_infra.yaml`)

The node's defined and detected roles are:
- **dns-sinkhole** — ad/tracker blocking DNS
- **reverse-proxy** — Caddy HTTP front-end
- **pxe-boot-server** — network boot file delivery

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:14 AM EST.*
