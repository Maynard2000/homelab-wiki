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

Pi-hole v6 uses the `pihole-FTL` binary for all configuration. The playbook enables loading of `/etc/dnsmasq.d` drop-in files via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom dnsmasq configuration to extend Pi-hole's behavior.

### 2. dnsmasq Drop-in Configurations

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE/TFTP boot server:
- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) from `/opt/infra/pxe`
- Enables TFTP with root at `/opt/infra/pxe`

**`05-raphael-dns.conf`** — Additional DNS entry:
- Maps `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). The tunnel user is `maynard`. This allows external access to the AI assistant's web interface through the Pi-hole node.

### 4. Caddy — Reverse Proxy

Caddy runs as a systemd service (`caddy.service`) on port **80**. Its configuration and data directories live under `/opt/infra/caddy/`, owned by user `maynard`.

### 5. Docker & Tailscale

Docker (`docker.io` + `docker-compose`) and Tailscale are installed for containerized workloads and mesh VPN access, respectively.

---

## How It's Deployed & Wired Together

### Deployment

The entire node is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

Key variables defined in the playbook:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

Secrets are loaded from `../vars/secrets.yml`.

### Data Flow

1. **DNS queries** from LAN devices → Pi-hole FTL (port 53) → upstream Cloudflare if not blocked
2. **DHCP/PXE requests** → dnsmasq (via FTL) → TFTP serves netboot.xyz from `/opt/infra/pxe`
3. **HTTP requests** → Caddy (port 80) → reverse-proxied to appropriate backend
4. **SSH tunnel** → autossh maintains persistent connection to `ai-master:8090`

### Systemd Units

| Service | Unit | Port | State |
|---------|------|------|-------|
| Pi-hole FTL | `pihole-FTL.service` | 53 | enabled/running |
| Caddy | `caddy.service` | 80 | enabled/running |

### Directory Structure

- `/opt/infra/` — base directory (owner: `maynard`)
- `/opt/infra/caddy/` — Caddy config + data
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/caddy/config/` — Caddy configuration files
- `/opt/infra/pxe/` — PXE boot files (TFTP root)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Translates domain names to IP addresses; Pi-hole intercepts all DNS to block ads |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses to devices joining the network |
| **PXE** | Preboot Execution Environment | Allows machines to boot over the network without local storage — used for provisioning new nodes |
| **TFTP** | Trivial File Transfer Protocol | Lightweight file transfer used by PXE to download boot images |
| **FTL** | Fast Telemetry Layer | Pi-hole v6's core engine handling DNS, DHCP, and blocking in a single binary |
| **SSH** | Secure Shell | Encrypted remote access protocol;

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:35 PM EST.*
