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

These entries let any device on the LAN reach internal services by friendly hostname without hard-coding IPs.

### 2. Dnsmasq Drop-In Files — PXE Boot & Custom DNS

Pi-hole v6 loads `/etc/dnsmasq.d/` when `misc.etc_dnsmasq_d` is set to `true`. The playbook deploys two drop-in files:

**`02-pxe.conf`** — PXE boot server configuration:
- Matches BIOS (client-arch 0) and EFI x86-64 (client-arch 7, 9) boot requests.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi` so they are excluded from generic netboot.
- Enables TFTP from `/opt/infra/pxe` and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` to non-RPi clients.

**`05-raphael-dns.conf`** — Adds an explicit dnsmasq address record for `raphael.home` → `192.168.1.2`.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner service. The tunnel runs under the `maynard` user account and auto-reconnects on failure.

### 4. Caddy — Reverse Proxy

Caddy runs as a systemd service (`caddy.service`) on port **80**. Its configuration and data directories live under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories), owned by `maynard`. Caddy is deployed via Docker Compose.

### 5. TFTP Server — PXE Boot File Delivery

The TFTP server is enabled through dnsmasq (`enable-tftp`) with its root at `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot files into this directory to support bare-metal provisioning.

### 6. Tailscale — VPN Mesh

Tailscale is installed via `apt` and provides WireGuard-based mesh VPN connectivity, allowing secure access to the Pi from outside the LAN without port forwarding.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. Installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) via `apt`.
2. Enables Pi-hole's dnsmasq.d loading with `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. Sets upstream DNS and local host records via `pihole-FTL --config` CLI commands.
4. Copies dnsmasq drop-in files to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart on change.
5. Creates the `/opt/infra/` directory tree owned by `maynard`.
6. Downloads PXE boot images into `/opt/infra/pxe`.

### Key Ports & Services

| Service | Port | Systemd Unit |
|---|---|---|
| Pi-hole FTL (DNS) | 53 | `pihole-FTL.service` |
| Caddy (HTTP) | 80 | `caddy.service` |
| TFTP (PXE) | 69 | via dnsmasq |
| autossh tunnel | 8090 | (user service) |

### Data Flow

```
LAN Client → DNS query → Pi-hole FTL (:53)
  ├─ Known domain → block or local record
  └─ Unknown → forward to 1.1.1.1 / 1.0.0.1

LAN Client → HTTP → Caddy (:80) → reverse proxy → upstream app

Bare-metal client → DHCP/PXE → dnsmasq → TFTP (:69) → /opt/infra/pxe

pihole → autossh → ai-master (:102) → port 8090 (Raphael Web Runner)
```

### Role Summary (from `profile_infra.yaml`)

The inventory defines three roles for this host: **dns-sinkhole**, **reverse-proxy**, and **pxe-boot-server**. All three are confirmed as detected and running.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole is the network's DNS server. |
| **FTL** | Faster Than Light | The core engine of Pi-hole v6 that handles DNS resolution, query logging, and ad blocking. |
| **PXE** | Preboot Execution Environment | Lets bare-metal machines boot from the network. Pi-hole's dnsm

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:52 AM EST.*
