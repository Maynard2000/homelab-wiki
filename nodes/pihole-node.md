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

- **Systemd unit:** `pihole-FTL.service` on port **53** (TCP/UDP), state: enabled
- Pi-hole v6 is configured to load drop-in configs from `/etc/dnsmasq.d/` via `pihole-FTL --config misc.etc_dnsmasq_d true`

### 2. dnsmasq Drop-in Configs — DHCP & PXE Boot

Two custom dnsmasq configuration files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE/TFTP boot server:
- Matches BIOS (arch 0) and EFI x86_64 (arch 7/9) clients
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`) and excludes them from netboot
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- TFTP root: `/opt/infra/pxe`
- Enables TFTP with DHCP logging

**`05-raphael-dns.conf`** — Additional DNS routing:
- Routes `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner. The tunnel runs under the `maynard` user account.

### 4. Caddy — Reverse Proxy

Caddy is configured as a reverse proxy with its data and config directories at:
- `/opt/infra/caddy/data`
- `/opt/infra/caddy/config`

- **Systemd unit:** `caddy.service` on port **80**, state: enabled

### 5. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) provides container runtime capability
- **Tailscale** provides mesh VPN connectivity for remote access

---

## Deployment & Wiring

### Ansible Playbook Flow

The playbook `homelab-iac/playbooks/pihole.yml` targets `hosts: pihole` with `become: true` and pulls secrets from `vars/secrets.yml`. Execution order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare resolvers
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with `.home` entries
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart on change
6. **Create directory structure** — `/opt/infra/`, `/opt/infra/caddy/`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` (all owned by `maynard`)

### Key Ports & Data Flows

| Service | Port | Protocol |
|---------|------|----------|
| Pi-hole FTL (DNS) | 53 | TCP/UDP |
| Caddy (HTTP) | 80 | TCP |
| Raphael tunnel | 8090 | TCP (SSH fwd) |
| TFTP (PXE) | 69 | UDP |

### Network Roles

Per `profile_infra.yaml`, the node's defined and detected roles are:
- **dns-sinkhole** — primary DNS for the LAN
- **reverse-proxy** — Caddy fronting services
- **pxe-boot-server** — netboot.xyz serving for bare-metal provisioning

The node is referenced in the inventory as the PXE/IaC role node, with its IP (`192.168.1.2`) used as the TFTP boot server address for all PXE clients on the network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:39 PM EST.*
