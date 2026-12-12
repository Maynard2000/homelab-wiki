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

The playbook enables Pi-hole v6's `/etc/dnsmasq.d` integration so custom dnsmasq drop-in files are loaded automatically.

### 2. dnsmasq Drop-in Configurations

Two custom configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures PXE boot support. It matches client architectures (BIOS, EFI x86_64), identifies Raspberry Pi MAC address ranges to exclude them from netboot, enables TFTP serving from `/opt/infra/pxe`, and directs non-Pi clients to `netboot.xyz.kpxe` or `netboot.xyz.efi` boot images.
- **`05-raphael-dns.conf`** — Adds a DNS address override mapping `raphael.home` to `192.168.1.2`.

### 3. PXE/TFTP Boot Server

The node serves network boot files from `/opt/infra/pxe`. This allows bare-metal machines on the LAN to boot via PXE (Preboot Execution Environment) using netboot.xyz images, enabling OS installation or rescue environments without physical media.

### 4. Caddy Reverse Proxy

Caddy runs as a reverse proxy on port **80** (systemd unit: `caddy.service`). Its configuration and data directories live under `/opt/infra/caddy/`, owned by user `maynard`. Caddy forwards requests to internal services based on hostname.

### 5. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner service. The tunnel user is `maynard`.

### 6. Docker & Tailscale

- **Docker/docker-compose** provides container runtime capability for workloads that need isolation.
- **Tailscale** provides mesh VPN access, allowing the node to be reached securely from outside the LAN.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` (root privileges). It loads secrets from `../vars/secrets.yml` and defines key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

### Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstream DNS** — Sets Cloudflare resolvers via `pihole-FTL --config dns.upstreams`.
4. **Configure local DNS hosts** — Registers `.home` domain entries via `pihole-FTL --config dns.hosts`.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers handler to restart `pihole-FTL`.
6. **Create directory structure** — Ensures `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` exist with correct ownership.

### Service & Port Summary

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| pihole-FTL | 53 (DNS) | `pihole-FTL.service` | enabled |
| Caddy | 80 (HTTP) | `caddy.service` | enabled |

### Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
  ├─ Blocked? → Sinkhole (NXDOMAIN)
  └─ Allowed? → Forward to 1.1.1.1 / 1.0.0.1

LAN Device → HTTP → Caddy (:80) → Reverse proxy → Internal service

PXE Client → DHCP request → dnsmasq → TFTP boot from /opt/infra/pxe

pihole → autossh → ai-master (192.168.1.102) :8090 (Raphael Web Runner)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Translates domain names to IP addresses; Pi-hole intercepts all DNS queries on the network |
| **DHCP** | Dynamic

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:30 PM EST.*
