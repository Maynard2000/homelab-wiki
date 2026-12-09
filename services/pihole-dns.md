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

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d` via the setting `misc.etc_dnsmasq_d true`.

### 2. Dnsmasq Drop-In Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support. This file:
- Matches client architectures (BIOS arch 0, EFI x86-64 arch 7/9)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and excludes them from generic PXE boot
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Logs DHCP activity

**`05-raphael-dns.conf`** — A single DNS override:
- `address=/raphael.home/192.168.1.2`

### 3. autossh — Persistent Tunnel to ai-master

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090**. The tunnel runs under the `maynard` user account. This exposes the Raphael Web Runner service on the Pi-hole host.

### 4. Docker & Caddy Reverse Proxy

Docker and Docker Compose are installed to run a **Caddy** reverse proxy. The playbook creates the directory structure under `/opt/infra/caddy/` (with `data` and `config` subdirectories), all owned by `maynard`. Caddy handles TLS termination and routes traffic to internal services.

### 5. TFTP Server for PXE Boot

The directory `/opt/infra/pxe` serves as the TFTP root for network booting. The playbook downloads Alpine Linux netboot images into this path. Combined with the `02-pxe.conf` dnsmasq drop-in, this enables bare-metal provisioning of x86 machines via netboot.xyz.

### 6. Tailscale VPN

Tailscale is installed to provide mesh VPN networking, allowing the Pi-hole node to participate in the broader homelab WireGuard/Tailscale overlay.

---

## How It Is Deployed & Wired Together

### Deployment Mechanism

Everything is provisioned by the Ansible playbook `pihole.yml`, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. Installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) via `apt`
2. Enables dnsmasq.d loading in Pi-hole FTL
3. Sets upstream DNS and local host records via `pihole-FTL --config`
4. Deploys dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Creates `/opt/infra` directory tree owned by `maynard`
6. Downloads PXE boot images

### Key Ports & Data Flows

| Service | Port | Direction |
|---|---|---|
| Pi-hole DNS | 53 (UDP/TCP) | Inbound from LAN |
| TFTP | 69 (UDP) | Inbound (PXE clients) |
| Caddy HTTP/HTTPS | 80/443 | Inbound (reverse proxy) |
| autossh tunnel | 8090 | Local forward → `ai-master` |

### Network Topology

- **LAN clients** → `192.168.1.2:53` → Pi-hole resolves or forwards to Cloudflare
- **PXE clients** → DHCP discovers `pihole` → TFTP fetches netboot.xyz from `/opt/infra/pxe`
- **External/internal HTTP** → Caddy (Docker) → routes to internal services
- **Raphael Web Runner** → autossh tunnel on port 8090 → `ai-master` (`192.168.1.102`)
- **VPN** → Tailscale mesh connects `pihole` to other homelab nodes

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:34 AM EST.*
