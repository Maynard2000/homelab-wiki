# Pi-hole DNS & Network Services

## Hardware Platform

Pi-hole runs on a **Raspberry Pi 4 Model B Rev 1.1** at `pihole` (`192.168.1.2`). The board carries a quad-core ARM Cortex-A72 (aarch64) clocked at 1500 MHz, with a 29.7 GB MMC block device (`mmcblk0`) and 2 GB of zram swap. Networking is handled by the onboard `bcmgenet` Ethernet controller (`eth0`, gigabit, MAC `dc:a6:32:4d:53:a4`); the Wi-Fi radio (`wlan0`, `brcmfmac`) is present but administratively down.

| Attribute | Value |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| CPU | Cortex-A72, 4 cores @ 1500 MHz |
| Storage | 29.7 GB MMC + 2 GB zram |
| Network | `eth0` — 1000 Mb/s, `bcmgenet` |
| Hostname / IP | `pihole` (`192.168.1.2`) |

---

## What Is Installed & Configured

The Ansible playbook `pihole.yml` provisions the following software stack on this host:

| Component | Purpose |
|---|---|
| **Pi-hole v6 (FTL)** | Network-wide DNS sinkhole & resolver |
| **Dnsmasq drop-ins** | PXE boot support and custom DNS records |
| **autossh** | Persistent SSH tunnel to `ai-master` |
| **Docker / Docker Compose** | Container runtime for Caddy reverse proxy |
| **Tailscale** | VPN mesh networking |
| **Caddy** | Reverse proxy (dirs under `/opt/infra/caddy`) |
| **TFTP server** | PXE boot file delivery from `/opt/infra/pxe` |

---

## Service-by-Service Breakdown

### 1. Pi-hole v6 — DNS Sinkhole & Upstream Resolution

Pi-hole's FTL engine acts as the primary DNS resolver for the entire `192.168.1.0/24` network. It forwards unresolved queries to two upstream providers:

- **1.1.1.1** (Cloudflare)
- **1.0.0.1** (Cloudflare secondary)

The playbook configures upstreams and local DNS host records via `pihole-FTL --config` commands. Five local DNS entries all resolve to `192.168.1.2`:

- `pihole.home`
- `jellyfin.home`
- `immich.home`
- `raphael.home`
- `wiki.home`

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d` (`misc.etc_dnsmasq_d true`), which enables the custom dnsmasq configurations below.

### 2. Dnsmasq Drop-In Configurations

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86-64 (client-arch 7, 9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot.xyz
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Logs DHCP activity

**`05-raphael-dns.conf`** — Custom DNS record:
- Maps `raphael.home` → `192.168.1.2`

### 3. autossh — Persistent Tunnel to `ai-master`

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`) on port **8090**, running as user `maynard`. This provides remote access to the Raphael Web Runner service.

### 4. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed to run a **Caddy** reverse proxy. The directory structure under `/opt/infra/caddy` (owned by `maynard`) includes:

- `/opt/infra/caddy/data` — Caddy data persistence
- `/opt/infra/caddy/config` — Caddy configuration files

### 5. Tailscale — VPN Mesh

Tailscale is installed and managed via the playbook, providing WireGuard-based mesh VPN connectivity across the homelab.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server (enabled via dnsmasq) serves boot files from `/opt/infra/pxe`, owned by `maynard`. The playbook downloads Alpine Linux netboot images to this directory.

---

## How It's Deployed & Wired Together

### Deployment Method

Everything is provisioned by the Ansible playbook **`pihole.yml`**, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Ports & Data Flows

| Service | Port / Protocol |
|---|---|
| Pi-hole DNS | 53 (UDP/TCP) |
| TFTP (PXE) | 69 (UDP) |
| DHCP (PXE) | 67 (UDP) |
| autossh tunnel | 8090 (TCP) |

### Directory Layout

| Path | Owner | Purpose |
|---|---|---|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy reverse proxy root |
| `/opt/infra/caddy/data` | `maynard` | Caddy persistent data |
| `/opt/infra/caddy/config` | `maynard` | Caddy config files |
| `/opt/infra/pxe` | `maynard` | PXE boot file root |
| `/etc/dnsmasq.d/` | `root` | Dnsmasq drop-in configs |

### Playbook Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with `["1.1.1.1", "1.0.0.1"]`
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with five `.home` entries
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart on change
6. **Create directory structure** — ensures `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` exist with correct ownership
7. **Download PXE images** — Alpine Linux netboot files to `/opt/infra/pxe`

### Network Topology

- **DNS clients** on `192.168.1.0/24` point to `192.168.1.2` for resolution
- **Upstream queries** flow to Cloudflare (`1.1.1.1`, `1.0.0.1`)
- **PXE clients** receive DHCP offers and TFTP boot files from this host
- **SSH tunnel** connects outbound to `ai-master` (`192.168.1.1

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:54 PM EST.*
