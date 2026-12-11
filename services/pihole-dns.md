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

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d` (via `pihole-FTL --config misc.etc_dnsmasq_d true`), which enables the custom dnsmasq configurations deployed by the playbook.

### 2. Dnsmasq Drop-In Configurations

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot
- Enables TFTP from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients

**`05-raphael-dns.conf`** — Additional DNS record:
- Maps `raphael.home` → `192.168.1.2`

### 3. Autossh Tunnel — Raphael Web Runner

A persistent SSH tunnel named `raphael-tunnel` is established to `ai-master` (`192.168.1.102`) on port **8090**, running as user `maynard`. This provides remote access to the Raphael Web Runner service hosted on the AI master node.

### 4. Caddy Reverse Proxy

Docker and Docker Compose are installed to run Caddy as a reverse proxy. The directory structure under `/opt/infra/caddy` (with `data` and `config` subdirectories) is owned by user `maynard`.

### 5. TFTP / PXE Boot Server

The `/opt/infra/pxe` directory serves as the TFTP root for PXE boot file delivery. Alpine Linux netboot images are downloaded during provisioning.

### 6. Tailscale VPN

Tailscale is installed via apt to provide mesh VPN networking across the homelab, enabling secure node-to-node communication independent of the local subnet.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is provisioned by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Variables & Addresses

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Data Flow Summary

1. **DNS queries** from any device on `192.168.1.0/24` hit Pi-hole at `192.168.1.2:53`. FTL resolves local `.home` records from its host list and forwards everything else upstream to Cloudflare.
2. **PXE boot requests** arrive via DHCP; dnsmasq drop-ins classify the client (Pi vs. x86) and serve the appropriate netboot.xyz binary over TFTP from `/opt/infra/pxe`.
3. **Raphael Web Runner** traffic reaches `ai-master` (`192.168.1.102`) through the autossh tunnel on port 8090, tunneled as user `maynard`.
4. **Caddy** (containerized via Docker Compose) sits behind the reverse proxy role, with config and TLS data persisted under `/opt/infra/caddy/`.

### Playbook Task Flow

1. Install packages: `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. Enable `/etc/dnsmasq.d` loading in Pi-hole v6
3. Configure upstream DNS servers via `pihole-FTL --config`
4. Configure local DNS host records via `pihole-FTL --config`
5. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
6. Create `/opt/infra` directory structure (caddy, caddy/data, caddy/config, pxe)
7. Download Alpine Linux netboot images for PXE

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:21 PM EST.*
