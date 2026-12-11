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

Pi-hole's FTL engine is the primary DNS resolver for the `192.168.1.0/24` network. It forwards unresolved queries to two upstream providers:

- **1.1.1.1** (Cloudflare)
- **1.0.0.1** (Cloudflare secondary)

Five local DNS entries all resolve to `192.168.1.2`:

- `pihole.home`
- `jellyfin.home`
- `immich.home`
- `raphael.home`
- `wiki.home`

These are configured via `pihole-FTL --config dns.hosts` commands in the playbook. The playbook also enables Pi-hole v6's loading of `/etc/dnsmasq.d/` drop-in files (`misc.etc_dnsmasq_d true`), which is how custom dnsmasq configs extend Pi-hole's behavior.

**Systemd unit:** `pihole-FTL.service` — port **53** (UDP/TCP), state: enabled.

### 2. Dnsmasq Drop-In Files

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:
- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot requests.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi` to exclude them from generic netboot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients from `192.168.1.2`.

**`05-raphael-dns.conf`** — Adds a local DNS record:
- `address=/raphael.home/192.168.1.2`

Changes to these files trigger a `pihole-FTL` restart via an Ansible handler.

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker container managed by Docker Compose. Configuration and data live under `/opt/infra/caddy/` (owned by user `maynard`). It listens on port **80** via the systemd unit `caddy.service`.

### 4. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner service. The tunnel user is `maynard`.

### 5. Tailscale — VPN Mesh

Tailscale is installed via apt and provides WireGuard-based mesh VPN connectivity, allowing the Pi to reach other homelab nodes securely from outside the LAN.

### 6. TFTP Server (via Dnsmasq)

PXE boot files are served from `/opt/infra/pxe` over TFTP (port **69** UDP). The playbook downloads Alpine Linux netboot images into this directory.

---

## How It's Wired Together

### Directory Structure

All directories under `/opt/infra` are owned by `maynard`:

- `/opt/infra/caddy/` — Caddyfile and config
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/caddy/config/` — Caddy certificates/state
- `/opt/infra/pxe/` — PXE boot images

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole FTL | 53 | UDP/TCP |
| Caddy | 80 | TCP |
| TFTP | 69 | UDP |
| autossh tunnel | 8090 | TCP |

### Deployment Flow

1. Ansible playbook `pihole.yml` targets `hosts: pihole` with `become: true`.
2. Secrets are loaded from `../vars/secrets.yml`.
3. Packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) are installed via apt.
4. Pi-hole FTL is configured via CLI commands (upstreams, local hosts, dnsmasq.d loading).
5. Dnsmasq drop-in files are copied to `/etc/dnsmasq.d/`, triggering a service restart.
6. Directory structure is created under `/opt/infra/`.
7. Alpine Linux netboot images are downloaded for PXE support.

### Key IP References

| Role | Hostname / IP |
|---|---|
| Pi-hole (DNS, proxy, PXE) | `pihole` (`192.168.1.2`) |
| Family Apps | `family_apps` (`192.168.1.10`) |
| AI Master (tunnel target) | `ai-master` (`192.168.1.102`) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Pi-hole is the network's DNS resolver — every hostname lookup flows through it |
| **FTL** | Fast Telephony Tools | The core engine inside Pi-hole v6 that handles DNS filtering and resolution |
| **PXE** | Preboot Execution Environment | Allows machines to boot over the network; Pi-hole's dnsmasq serves boot files via TFTP |
| **TFTP** | Trivial File Transfer Protocol | Lightweight protocol used to deliver PXE boot images (port 69) |
| **EFI** | Extensible Firmware Interface | Modern boot firmware standard; `02-pxe.conf` serves EFI boot files for x86 clients |
| **BIOS** | Basic Input/Output System |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:40 PM EST.*
