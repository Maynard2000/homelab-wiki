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

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### 2. Dnsmasq Drop-In Configurations

Two custom drop-in files are deployed under `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot.xyz PXE boot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.

**`05-raphael-dns.conf`** — Custom DNS record:
- Routes `raphael.home` to `192.168.1.2`.

### 3. Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). The tunnel runs as user `maynard`.

### 4. Docker & Caddy Reverse Proxy

Docker and Docker Compose are installed to run Caddy as a reverse proxy. The directory structure under `/opt/infra/caddy` (owned by `maynard`) includes:

- `/opt/infra/caddy/data` — persistent data
- `/opt/infra/caddy/config` — Caddy configuration

### 5. TFTP Server

The TFTP service (enabled via dnsmasq) serves PXE boot files from `/opt/infra/pxe`, owned by `maynard`.

### 6. Tailscale

Tailscale is installed for VPN mesh networking, providing secure remote access to the homelab.

---

## Deployment & Wiring

### Ansible Playbook Flow

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Task Sequence

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare IPs.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with five `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`; triggers `pihole-FTL` restart on change.
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe`, all owned by `maynard`.

### Data Flow Summary

```
Client DNS query → Pi-hole FTL (port 53)
  ├─ Blocked domain → NXDOMAIN / sinkhole
  ├─ Local .home record → 192.168.1.2
  └─ Unknown → upstream (1.1.1.1 / 1.0.0.1)

PXE client boot → DHCP request → Pi-hole dnsmasq
  ├─ RPi MAC → excluded from netboot.xyz
  └─ BIOS/EFI x86 → TFTP from /opt/infra/pxe

Raphael Web Runner → autossh tunnel (port 8090) → ai-master (192.168.1.102)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:40 AM EST.*
