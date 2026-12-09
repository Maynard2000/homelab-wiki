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

Pi-hole v6 is explicitly configured to load drop-in files from `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### 2. Dnsmasq Drop-In Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7/9) boot requests.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot.xyz PXE boot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.

**`05-raphael-dns.conf`** — Custom DNS record:
- Maps `raphael.home` → `192.168.1.2`.

Changes to drop-in files trigger a `pihole-FTL` restart via handler.

### 3. autossh — SSH Tunnel to ai-master

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`) on **port 8090**, running as user `maynard`. This provides remote access to the Raphael Web Runner service.

### 4. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed via apt. The directory structure under `/opt/infra/caddy` (with `data/` and `config/` subdirectories) is prepared for a Caddy reverse proxy container, owned by user `maynard`.

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide VPN mesh networking across the homelab, enabling secure remote access and inter-node communication.

### 6. TFTP / PXE Boot

The TFTP server (enabled through dnsmasq) serves PXE boot files from `/opt/infra/pxe`, allowing bare-metal x86 machines on the network to boot via netboot.xyz.

---

## How It's Wired Together

| Service | Port / Protocol | Notes |
|---|---|---|
| Pi-hole FTL | 53 (DNS) | Primary resolver for LAN |
| TFTP | 69 (UDP) | PXE boot files |
| autossh tunnel | 8090 (TCP) | To `ai-master` (`192.168.1.102`) |

**Deployment flow:**

1. Ansible playbook `pihole.yml` targets `hosts: pihole` with `become: true`.
2. Packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) are installed via apt.
3. Pi-hole FTL is configured via CLI commands for upstreams, local DNS hosts, and dnsmasq.d loading.
4. Custom dnsmasq drop-ins are copied to `/etc/dnsmasq.d/`, triggering an FTL restart.
5. The `/opt/infra` directory tree is created for Caddy and PXE assets.

**Data flow:** All LAN DNS queries hit Pi-hole on port 53 → blocked domains are sinkholed → unresolved queries forward to Cloudflare (1.1.1.1 / 1.0.0.1). Local `.home` names resolve directly to `192.168.1.2`. PXE clients receive boot instructions via DHCP/TFTP from the same host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:22 AM EST.*
