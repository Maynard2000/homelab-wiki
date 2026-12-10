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

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d` (via `misc.etc_dnsmasq_d true`), which enables the custom dnsmasq configurations below.

### 2. Dnsmasq Drop-In Configurations

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`) and excludes them from netboot.xyz
- Enables TFTP serving from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients via DHCP boot tags

**`05-raphael-dns.conf`** — Custom DNS override:
- Routes `raphael.home` to `192.168.1.2`

### 3. autossh — Persistent Tunnel to ai-master

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`) on **port 8090**, running under the `maynard` user account. This provides remote access to the Raphael Web Runner service.

### 4. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed to run a Caddy reverse proxy. The directory structure under `/opt/infra/caddy` (owned by `maynard`) includes:

- `/opt/infra/caddy/data` — persistent Caddy data
- `/opt/infra/caddy/config` — Caddy configuration files

### 5. TFTP Server — PXE Boot Delivery

The `/opt/infra/pxe` directory serves as the TFTP root for PXE boot file delivery, integrated with the dnsmasq PXE configuration above.

### 6. Tailscale — VPN Mesh

Tailscale is installed to provide WireGuard-based mesh VPN connectivity across the homelab, enabling secure access to `pihole` from outside the local network.

---

## How It Is Deployed & Wired Together

The entire stack is provisioned by the Ansible playbook `pihole.yml`, which targets `hosts: pihole` with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

**Deployment sequence:**

1. **Package install** — `apt` installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`
2. **Pi-hole FTL config** — Three `pihole-FTL --config` commands set dnsmasq.d loading, upstream DNS, and local host records
3. **Dnsmasq drop-ins** — Custom `.conf` files are copied to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart via handler
4. **Directory scaffolding** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, and `/opt/infra/pxe` are created with `maynard` ownership

**Key network flows:**

| Source | Destination | Port / Protocol |
|---|---|---|
| LAN clients | `pihole` (`192.168.1.2`) | 53 / DNS |
| `pihole` | `1.1.1.1`, `1.0.0.1` | 53 / DNS upstream |
| `pihole` | `ai-master` (`192.168.1.102`) | 8090 / SSH tunnel |
| PXE clients | `pihole` (`192.168.1.2`) | 69 / TFTP |

The playbook also references `family_apps_ip` (`192.168.1.10`) as a variable, indicating integration with other homelab services, though no direct configuration targets that host in this playbook.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:40 PM EST.*
