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

The playbook also enables Pi-hole v6's legacy drop-in directory (`/etc/dnsmasq.d`) via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom dnsmasq configuration files to be layered on top.

### 2. Dnsmasq Drop-In Files

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches client architectures: BIOS (`option:client-arch,0`), EFI x86-64 (`option:client-arch,7` and `9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and tags them as `rpi`
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- Provides a "Raspberry Pi Boot" PXE service prompt

**`05-raphael-dns.conf`** — Additional DNS record:

- Maps `raphael.home` → `192.168.1.2`

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker container managed via Docker Compose, listening on **port 80**. Its configuration and data live under `/opt/infra/caddy/` (with `config/` and `data/` subdirectories). The systemd unit is `caddy.service`.

### 4. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local **port 8090** to the Raphael Web Runner service. The tunnel runs under the `maynard` user account.

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide encrypted WireGuard-based mesh VPN access to the Pi from anywhere, enabling remote management without port forwarding.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server (enabled via dnsmasq's `enable-tftp` directive) serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images to this directory for PXE-based OS provisioning.

---

## How It's Wired Together

### Deployment Flow

The entire stack is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

Key deployment steps:

1. **Package install** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt
2. **Pi-hole v6 configuration** — upstreams, local hosts, dnsmasq.d enabled
3. **Dnsmasq drop-ins** — PXE and DNS config files copied to `/etc/dnsmasq.d/`
4. **Directory structure** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` created under `maynard`
5. **PXE images** — Alpine Linux netboot files downloaded to `/opt/infra/pxe`
6. **Tunnels & services** — autossh tunnel and Caddy container configured

### Port & Service Map

| Service | Port | Unit / Runtime |
|---|---|---|
| Pi-hole FTL (DNS) | 53 (UDP/TCP) | `pihole-FTL.service` |
| Caddy (HTTP proxy) | 80 | `caddy.service` (Docker) |
| autossh tunnel | 8090 | systemd (autossh) |
| TFTP | 69 (UDP) | dnsmasq built-in |

### Network Traffic Flow

- **DNS queries** from any device on `192.168.1.0/24` → Pi-hole (`192.168.1.2:53`) → upstream Cloudflare resolvers
- **HTTP requests** to `*.home` domains → Caddy (`:80`) → proxied to appropriate backend
- **PXE boot** requests → dnsmasq DHCP match → TFTP (`:69`) serves netboot.xyz or Alpine images
- **Raphael tunnel** → autossh maintains SSH to `ai-master` (`192.168.1.102`), exposing port 8090 locally

### Key Variables (from playbook)

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:15 PM EST.*
