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

Pi-hole FTL is configured to load drop-in files from `/etc/dnsmasq.d` (via `pihole-FTL --config misc.etc_dnsmasq_d true`), which enables the custom dnsmasq configurations deployed by the playbook.

### 2. dnsmasq — DHCP & PXE Boot Server

Pi-hole's embedded dnsmasq engine also handles DHCP and PXE network booting. The playbook deploys two custom drop-in config files:

**`02-pxe.conf`** — PXE/TFTP boot infrastructure:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and excludes them from netboot.xyz
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients via DHCP boot tags

**`05-raphael-dns.conf`** — Additional DNS override:
- Resolves `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`) on port **8090**, forwarding the Raphael Web Runner service. The tunnel runs under the `maynard` user account.

### 4. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) is installed for containerized workloads.
- **Tailscale** provides mesh VPN access to the node from anywhere.

### 5. Caddy & PXE Directory Structure

The playbook creates the following directory tree owned by `maynard`:

- `/opt/infra/` — base infrastructure directory
- `/opt/infra/caddy/` — Caddy reverse proxy root
- `/opt/infra/caddy/data/` — Caddy data store
- `/opt/infra/caddy/config/` — Caddy configuration
- `/opt/infra/pxe/` — TFTP boot file root

---

## How It's Deployed & Wired Together

### Deployment

The entire node is provisioned via a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

It targets `hosts: pihole`, runs with `become: true` (root), and pulls secrets from `../vars/secrets.yml`.

### Key Playbook Tasks (in order)

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — five `.home` entries via `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart on change
6. **Create directory structure** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}`
7. **Download Alpine Linux** — base image for PXE boot provisioning

### Network Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
                            ├─ Blocked (ad/tracker domain)
                            └─ Forwarded → 1.1.1.1 / 1.0.0.1
                            
LAN Device → DHCP request → Pi-hole FTL
                            ├─ IP lease assigned
                            └─ PXE boot file (netboot.xyz) for non-RPi

External → SSH → ai-master (192.168.1.102:8090) via autossh tunnel
```

### Key Ports

- **53/UDP+TCP** — DNS (Pi-hole FTL)
- **67/UDP** — DHCP (dnsmasq)
- **69/UDP** — TFTP (PXE boot files)
- **8090** — Raphael Web Runner tunnel endpoint

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:59 PM EST.*
