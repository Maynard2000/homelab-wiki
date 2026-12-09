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

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d` (via `pihole-FTL --config misc.etc_dnsmasq_d true`), which enables the custom dnsmasq configurations below.

### 2. Dnsmasq Drop-In Configurations

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf` — PXE Boot Support**

This file enables TFTP-based network booting for x86 machines on the LAN. It:

- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7/9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from PXE boot
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`
- Logs all DHCP activity

**`05-raphael-dns.conf` — Raphael DNS Record**

A single-line override: `address=/raphael.home/192.168.1.2`, ensuring `raphael.home` resolves to the Pi-hole host.

### 3. Autossh — SSH Tunnel to `ai-master`

An autossh tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`) as user `maynard`, forwarding local port **8090**. This exposes the Raphael Web Runner service running on `ai-master` through the Pi-hole host.

### 4. Caddy Reverse Proxy

Docker and Docker Compose are installed to run Caddy as a reverse proxy. The directory structure under `/opt/infra/caddy` (with `data/` and `config/` subdirectories) is owned by user `maynard`. Caddy sits in front of internal services, providing TLS termination and routing.

### 5. TFTP Server

The TFTP service is enabled via the dnsmasq drop-in and serves PXE boot files from `/opt/infra/pxe`. The playbook also downloads Alpine Linux netboot images into this directory.

### 6. Tailscale

Tailscale is installed via `apt` to provide VPN mesh networking, allowing the Pi to participate in a zero-config WireGuard-based overlay network alongside other homelab nodes.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is provisioned by the Ansible playbook **`pihole.yml`**, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Ports & Data Flows

| Service | Port | Direction |
|---|---|---|
| Pi-hole DNS | 53 (UDP/TCP) | Inbound — all LAN clients |
| TFTP | 69 (UDP) | Inbound — PXE boot clients |
| Autossh tunnel | 8090 (TCP) | Outbound to `ai-master` (`192.168.1.102`) |
| Caddy (Docker) | 80/443 (TCP) | Inbound — reverse proxy |

### Directory Layout

- `/opt/infra/` — base directory (owner: `maynard`)
  - `/opt/infra/caddy/` — Caddy config, data, and runtime
  - `/opt/infra/pxe/` — PXE boot images (netboot.xyz, Alpine)
- `/etc/dnsmasq.d/` — custom dnsmasq drop-ins (`02-pxe.conf`, `05-raphael-dns.conf`)

### Configuration Flow

1. Ansible installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`)
2. Pi-hole FTL is configured via CLI commands for upstreams and local DNS hosts
3. Dnsmasq drop-ins are copied to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart via handler
4. Directory structure is created under `/opt/infra/`
5. PXE boot images are downloaded to `/opt/infra/pxe/`
6. Autossh tunnel is established to `ai-master` on port 8090

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:27 AM EST.*
