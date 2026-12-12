# Pi-hole DNS & Network Services

Pi-hole is the homelab's front door for DNS resolution, network boot, and reverse-proxy traffic. It runs on a Raspberry Pi 4 at `pihole` (`192.168.1.2`) and is fully provisioned by the Ansible playbook `pihole.yml`.

---

## Hardware Platform

| Attribute | Value |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| CPU | Cortex-A72, 4 cores @ 1500 MHz (aarch64) |
| Storage | 29.7 GB MMC (`mmcblk0`) + 2 GB zram |
| Network | `eth0` — 1000 Mb/s, `bcmgenet` |
| Hostname / IP | `pihole` (`192.168.1.2`) |

The Wi-Fi radio (`wlan0`, `brcmfmac`, MAC `dc:a6:32:4d:53:a5`) is present but administratively down. All networking runs over the onboard gigabit Ethernet port.

---

## What Is Installed & Configured

The Ansible playbook `pihole.yml` provisions the following stack:

| Component | Purpose |
|---|---|
| **Pi-hole v6 (FTL)** | Network-wide DNS sinkhole & resolver |
| **Dnsmasq drop-ins** | PXE boot support, custom DNS records |
| **autossh** | Persistent SSH tunnel to `ai-master` |
| **Docker / Docker Compose** | Container runtime for Caddy |
| **Tailscale** | VPN mesh networking |
| **Caddy** | Reverse proxy (`/opt/infra/caddy`) |
| **TFTP server** | PXE boot file delivery (`/opt/infra/pxe`) |

---

## Service-by-Service Breakdown

### 1. Pi-hole v6 — DNS Sinkhole & Upstream Resolution

Pi-hole's FTL engine is the primary DNS resolver for the `192.168.1.0/24` network. It listens on **port 53** (UDP/TCP) via the systemd unit `pihole-FTL.service`.

**Upstream resolvers** (configured via `pihole-FTL --config dns.upstreams`):

- **1.1.1.1** (Cloudflare)
- **1.0.0.1** (Cloudflare secondary)

**Five local DNS entries** all resolve to `192.168.1.2` (configured via `pihole-FTL --config dns.hosts`):

- `pihole.home`
- `jellyfin.home`
- `immich.home`
- `raphael.home`
- `wiki.home`

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d/` (enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`).

### 2. Dnsmasq Drop-In Files

Two custom drop-in files are deployed by the playbook:

**`02-pxe.conf`** — PXE boot support:

- Matches client architectures: BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and tags them as `rpi`
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` to BIOS clients and `netboot.xyz.efi` to EFI clients (excluding Raspberry Pis)
- Logs DHCP activity (`log-dhcp`)

**`05-raphael-dns.conf`** — Custom DNS record:

- Maps `raphael.home` to `192.168.1.2`

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker container and listens on **port 80** via the systemd unit `caddy.service`. Its configuration and data directories live under `/opt/infra/caddy/` (owned by user `maynard`):

- `/opt/infra/caddy/` — base directory
- `/opt/infra/caddy/data/` — runtime data
- `/opt/infra/caddy/config/` — Caddyfile and TLS config

### 4. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding **port 8090** for the Raphael Web Runner. The tunnel runs under user `maynard`.

### 5. Tailscale — VPN Mesh

Tailscale is installed via `apt` and provides encrypted WireGuard-based mesh networking, allowing remote access to the Pi and other homelab nodes without port forwarding.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server is enabled through dnsmasq (`enable-tftp`) and serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images into this directory.

---

## Deployment & Wiring

### Ansible Playbook Flow (`pihole.yml`)

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart on change
6. **Create directory structure** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` owned by `maynard`
7. **Download PXE boot images** — Alpine Linux netboot files into `/opt/infra/pxe`

### Key Ports & Data Flows

| Service | Port | Protocol |
|---|---|---|
| Pi-hole FTL | 53 | UDP/TCP (DNS) |
| Caddy | 80 | TCP (HTTP) |
| TFTP (dnsmasq) | 69 | UDP (boot files) |
| autossh tunnel | 8090 | TCP (Raphael) |

### Traffic Flow

1. **DNS queries** from any device on `192.168.1.0/24` hit `pihole` on port 53. Pi-hole checks its blocklist and local DNS entries first; unmatched queries forward to Cloudflare (`1.1.1.1` / `1.0.0.1`).
2. **HTTP requests** to homelab services hit Caddy on port 80, which reverse-proxies to the appropriate backend.
3. **PXE boot** requests from new machines are matched by dnsmasq's DHCP logic; BIOS/EFI clients receive `netboot.xyz` boot files via TFTP from `/opt/infra/pxe`.
4. **Raphael tunnel** — autossh maintains a persistent connection to `ai-master` (`192.168.1.102`), exposing port 8090 for the Raphael Web Runner.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole is the homelab's DNS server. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:56 PM EST.*
