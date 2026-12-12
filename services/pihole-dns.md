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

The playbook also enables Pi-hole v6's compatibility mode for `/etc/dnsmasq.d/` drop-in files (`pihole-FTL --config misc.etc_dnsmasq_d true`), allowing traditional dnsmasq config snippets to extend Pi-hole's behavior.

### 2. Dnsmasq Drop-In Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:`, `e4:5f:01:`, `d8:3a:dd:`, `2c:cf:67:`) and excludes them from generic PXE boot
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients via `dhcp-boot`

**`05-raphael-dns.conf`** — Additional DNS record:

- Maps `raphael.home` → `192.168.1.2`

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker container, listening on **port 80**. Its configuration and data live under `/opt/infra/caddy/` (subdirectories `config/` and `data/`), owned by user `maynard`. The systemd unit is `caddy.service`.

### 4. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding **port 8090** for the Raphael Web Runner. The tunnel user is `maynard`.

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide encrypted mesh VPN access across the homelab, enabling remote access without port forwarding.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server (enabled via dnsmasq's `enable-tftp` directive) serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images into this directory.

---

## How It's Wired Together

### Deployment Flow

1. **Ansible playbook** `pihole.yml` targets `hosts: pihole` with `become: true` (root privileges)
2. Secrets are loaded from `../vars/secrets.yml`
3. Packages installed: `autossh`, `docker.io`, `docker-compose`, `tailscale`
4. Pi-hole FTL is configured via CLI commands (upstreams, local hosts, dnsmasq.d loading)
5. Dnsmasq drop-ins are copied to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart via handler
6. Directory structure under `/opt/infra/` is created with proper ownership

### Port & Service Map

| Service | Port | Unit / Runtime |
|---|---|---|
| Pi-hole FTL (DNS) | 53 (UDP/TCP) | `pihole-FTL.service` |
| Caddy (HTTP proxy) | 80 | `caddy.service` (Docker) |
| autossh tunnel | 8090 → `ai-master` | systemd service |
| TFTP (PXE boot) | 69 (UDP) | via dnsmasq |

### Data Flow

```
Client device → DNS query → Pi-hole FTL (:53)
                              ├─ Local match → 192.168.1.2
                              └─ Upstream → 1.1.1.1 / 1.0.0.1
                              
Client device → HTTP → Caddy (:80) → reverse proxy to backend

PXE client → DHCP → Pi-hole dnsmasq → TFTP (:69) → netboot.xyz

Pi-hole → autossh → ai-master (192.168.1.102):8090
```

### Key Variables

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
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole is the homelab's DNS server. |
| **FTL** | Forked The Lighttpd | Pi-hole v6's core engine — handles DNS query processing, blocking, and caching in a single binary. |
| **PXE** | Preboot Execution Environment | Allows machines to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:54 AM EST.*
