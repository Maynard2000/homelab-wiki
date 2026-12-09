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

Pi-hole v6 is configured to load custom dnsmasq drop-in files from `/etc/dnsmasq.d/` via the command `pihole-FTL --config misc.etc_dnsmasq_d true`.

### 2. dnsmasq — DHCP & PXE Boot Server

dnsmasq runs embedded inside Pi-hole's FTL engine and provides DHCP and TFTP services. A custom drop-in file `02-pxe.conf` configures PXE boot for x86 machines on the network:

- **BIOS clients** receive `netboot.xyz.kpxe`
- **EFI x86-64 clients** receive `netboot.xyz.efi`
- **Raspberry Pi devices** (matched by MAC prefix) are excluded from netboot.xyz PXE
- **TFTP root** is set to `/opt/infra/pxe`
- DHCP logging is enabled

A second drop-in `05-raphael-dns.conf` adds a DNS override:

```
address=/raphael.home/192.168.1.2
```

### 3. autossh — SSH Tunnel to ai-master

An autossh tunnel named `raphael-tunnel` maintains a persistent connection to `ai-master` (`192.168.1.102`) on **port 8090**, running under the `maynard` user account. This exposes the Raphael Web Runner service through the Pi-hole node.

### 4. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) is installed for containerized workloads.
- **Tailscale** provides mesh VPN access, allowing remote management without port forwarding.

### 5. Caddy & PXE Directory Structure

The playbook creates the following directory tree under `/opt/infra/`, owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy reverse proxy root
- `/opt/infra/caddy/data/` — Caddy data store
- `/opt/infra/caddy/config/` — Caddy configuration
- `/opt/infra/pxe/` — PXE/TFTP boot files

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The entire node is provisioned by `homelab-iac/playbooks/pihole.yml`, which targets `hosts: pihole` with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `192.168.1.102` |
| `family_apps_ip` | `192.168.1.10` |
| `tunnel_user` | `maynard` |

### Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare IPs
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with `.home` entries
5. **Deploy dnsmasq drop-ins** — copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, then restart `pihole-FTL`
6. **Create directory structure** — `/opt/infra/` tree for Caddy and PXE
7. **Download boot images** — Alpine Linux netboot files for PXE serving

### Data Flow Summary

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                            ├─ Blocked (ad/tracker domain)
                            ├─ Local resolve (.home → 192.168.1.2)
                            └─ Forward → 1.1.1.1 / 1.0.0.1

LAN Device → DHCP request → dnsmasq (FTL)
                            ├─ x86 BIOS/EFI → netboot.xyz PXE
                            └─ RPi MAC → excluded from PXE

External → SSH :8090 → autossh tunnel → ai-master (192.168.1.102)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:40 AM EST.*
