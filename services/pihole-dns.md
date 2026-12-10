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

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`, enabling the custom dnsmasq configuration files deployed by the playbook.

### 2. Dnsmasq Drop-In Configurations

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from generic PXE boot
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Logs DHCP activity

**`05-raphael-dns.conf`** — Custom DNS record:
- Resolves `raphael.home` to `192.168.1.2`

### 3. Autossh — SSH Tunnel to `ai-master`

A persistent SSH tunnel named `raphael-tunnel` is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). The tunnel runs under the `maynard` user account.

### 4. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed to run Caddy as a reverse proxy. The playbook creates the following directory structure under `/opt/infra/`, all owned by `maynard`:

- `/opt/infra/caddy/` — Caddy root
- `/opt/infra/caddy/data/` — Caddy data volume
- `/opt/infra/caddy/config/` — Caddy configuration volume

### 5. TFTP Server — PXE Boot Delivery

The TFTP server serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images to this directory for PXE boot provisioning of new nodes.

### 6. Tailscale — VPN Mesh

Tailscale is installed to provide WireGuard-based VPN mesh networking, allowing secure access to the Pi-hole host from outside the local network.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is provisioned via the Ansible playbook `homelab-iac/playbooks/pihole.yml`, which targets `hosts: pihole` with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Data Flow Summary

1. **DNS queries** from any device on `192.168.1.0/24` hit Pi-hole on port **53** → FTL checks blocklists and local DNS records → unresolved queries forward to Cloudflare (`1.1.1.1`, `1.0.0.1`).
2. **PXE boot requests** arrive via DHCP → dnsmasq matches client architecture and MAC → non-Pi clients receive `netboot.xyz` boot files via TFTP (port **69**) from `/opt/infra/pxe`.
3. **Raphael Web Runner** traffic flows through the autossh tunnel on port **8090** → SSH-tunneled to `ai-master` (`192.168.1.102`).
4. **Reverse proxy** requests hit Caddy (running in Docker) → Caddy routes to appropriate backend services.

### Playbook Task Sequence

1. Install packages: `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. Enable Pi-hole v6 to load `/etc/dnsmasq.d` drop-ins
3. Configure upstream DNS servers via `pihole-FTL --config`
4. Configure local DNS host records via `pihole-FTL --config`
5. Deploy custom dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
6. Create `/opt/infra` directory structure for Caddy and PXE
7. Download Alpine Linux netboot images for PXE provisioning

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:09 PM EST.*
