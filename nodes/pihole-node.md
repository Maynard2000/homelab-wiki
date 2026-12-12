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

The playbook enables Pi-hole v6's `/etc/dnsmasq.d` integration via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom dnsmasq drop-in files to extend DNS and DHCP behavior.

### 2. dnsmasq Drop-in Configurations

Two custom configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures DHCP matching for BIOS and EFI x86_64 clients, identifies Raspberry Pi devices by MAC prefix, enables TFTP serving from `/opt/infra/pxe`, and directs non-Pi clients to `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (UEFI) for network booting.
- **`05-raphael-dns.conf`** — Adds a static DNS entry mapping `raphael.home` to `192.168.1.2`.

### 3. PXE/TFTP Boot Server

The node serves network boot files from `/opt/infra/pxe`. The DHCP configuration matches client architecture (BIOS arch 0, EFI x86_64 arch 7/9) and Raspberry Pi MAC prefixes, then hands out the appropriate netboot.xyz bootloader image. This enables bare-metal provisioning of new machines on the LAN.

### 4. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner service. The tunnel user is `maynard`.

### 5. Caddy Reverse Proxy

Caddy runs on port **80** as a systemd service (`caddy.service`). Its configuration and data directories live at `/opt/infra/caddy/` (with subdirectories `data/` and `config/`), owned by user `maynard`.

### 6. Docker & Tailscale

- **Docker** (`docker.io` + `docker-compose`) provides container runtime capability for additional workloads.
- **Tailscale** provides mesh VPN connectivity, allowing the node to be reached securely from outside the LAN.

---

## How It Is Deployed & Wired Together

### Deployment Method

The entire node is provisioned by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, which targets `hosts: pihole` with `become: true` (root privileges). It loads secrets from `../vars/secrets.yml` and defines key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

### Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Enable dnsmasq.d integration** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config dns.upstreams`.
4. **Set local DNS hosts** — Five `.home` domain entries via `pihole-FTL --config dns.hosts`.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart on change.
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy/{data,config}`, `/opt/infra/pxe` owned by `maynard`.
7. **Download boot images** — Alpine Linux and netboot.xyz files for PXE serving.

### Ports & Services Summary

| Service | Port | Systemd Unit |
|---------|------|--------------|
| Pi-hole FTL (DNS/DHCP) | 53 | `pihole-FTL.service` |
| Caddy (HTTP) | 80 | `caddy.service` |
| autossh tunnel | 8090 (local) | managed via autossh |

### Data Flow

```
LAN Device → DNS query → Pi-hole (192.168.1.2:53)
  ├─ Blocked domain → NXDOMAIN
  ├─ Local .home entry → resolves to 192.168.1.2
  └─ External domain → forwards to 1.1.1.1 / 1.0.0.1

LAN Device → DHCP request → Pi-hole dnsmasq
  ├─ Raspberry Pi MAC → PXE boot prompt
  └─ BIOS/EFI client → netboot.xyz image via T

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:24 AM EST.*
