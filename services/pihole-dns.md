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

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and excludes them from netboot.xyz PXE boot
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Logs DHCP activity

**`05-raphael-dns.conf`** — Custom DNS record:
- Routes `raphael.home` to `192.168.1.2`

### 3. autossh — SSH Tunnel to ai-master

A persistent SSH tunnel named `raphael-tunnel` is maintained to `ai-master` (`192.168.1.102`), forwarding local port **8090**. The tunnel runs under the `maynard` user account and provides access to the Raphael Web Runner service hosted on ai-master.

### 4. Docker & Caddy Reverse Proxy

Docker and Docker Compose are installed to run Caddy as a reverse proxy. The directory structure under `/opt/infra/caddy` is owned by `maynard`:

- `/opt/infra/caddy/` — base directory
- `/opt/infra/caddy/data/` — Caddy data persistence
- `/opt/infra/caddy/config/` — Caddy configuration files

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide WireGuard-based VPN mesh networking, allowing secure access to the Pi-hole node from outside the local network.

### 6. TFTP / PXE Boot Server

The `/opt/infra/pxe` directory serves as the TFTP root for network booting. Alpine Linux images are downloaded by the playbook to support PXE boot workflows for lab nodes.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is provisioned via the Ansible playbook `pihole.yml`, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. Installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) via `apt`
2. Enables Pi-hole v6's `/etc/dnsmasq.d` loading
3. Sets upstream DNS servers and local host records via `pihole-FTL --config`
4. Deploys dnsmasq drop-in files (notifying a `pihole-FTL` restart on change)
5. Creates the `/opt/infra` directory tree owned by `maynard`
6. Downloads Alpine Linux for PXE boot support

### Key Ports & Data Flows

- **Port 53** — Pi-hole FTL DNS resolver (primary network DNS)
- **Port 69/UDP** — TFTP for PXE boot file delivery
- **Port 8090** — autossh tunnel to Raphael Web Runner on `ai-master` (`192.168.1.102`)
- **DHCP** — Pi-hole's built-in DHCP server handles lease assignments and PXE boot tags

### Referenced Nodes

| Node | IP | Role |
|---|---|---|
| `pihole` | `192.168.1.2` | DNS, DHCP, PXE, reverse proxy |
| `family_apps` | `192.168.1.10` | Application host |
| `ai-master` | `192.168.1.102` | Raphael Web Runner (tunnel target) |

### DNS Resolution Flow

1. Client queries `pihole` (`192.168.1.2`) for a hostname
2. Pi-hole checks local host records (the five `.home` entries)
3. If no match, query is forwarded to Cloudflare (`1.1.1.1` / `1.0.0.1`)
4. Ad-list matching blocks known tracker/ad domains at the sinkhole level

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:46 PM EST.*
