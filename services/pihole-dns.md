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

The playbook also enables Pi-hole's legacy drop-in directory (`misc.etc_dnsmasq_d true`) so that custom dnsmasq configuration files in `/etc/dnsmasq.d/` are loaded alongside Pi-hole's own config.

### 2. Dnsmasq Drop-In Files

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches client architectures: BIOS (arch 0), EFI x86_64 (arch 7 & 9)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and tags them `rpi`
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- Provides a "Raspberry Pi Boot" PXE prompt for Pi devices

**`05-raphael-dns.conf`** — Additional DNS record:

- Maps `raphael.home` → `192.168.1.2`

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker container managed by Docker Compose, serving as the homelab's reverse proxy on **port 80**. Its configuration and data live under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories), owned by user `maynard`. The systemd unit is `caddy.service`.

### 4. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding **port 8090** for the Raphael Web Runner. The tunnel runs under user `maynard` and auto-reconnects on failure.

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide WireGuard-based mesh VPN connectivity, allowing remote access to the homelab without port forwarding.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server (enabled via dnsmasq's `enable-tftp` directive) serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images to this directory for bare-metal provisioning.

---

## How It's Wired Together

### Deployment Flow

The entire stack is provisioned by `homelab-iac/playbooks/pihole.yml`, an Ansible playbook targeting `hosts: pihole` with `become: true`. It reads secrets from `../vars/secrets.yml` and uses these key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Port & Service Map

| Service | Port | Unit / Runtime |
|---|---|---|
| Pi-hole FTL (DNS) | 53 (UDP/TCP) | `pihole-FTL.service` |
| Caddy (HTTP proxy) | 80 | `caddy.service` (Docker) |
| autossh tunnel | 8090 (forwarded) | systemd service |
| TFTP | 69 (UDP) | via dnsmasq |

### Data Flow

1. **DNS queries** from any device on `192.168.1.0/24` hit Pi-hole on port 53. Known domains resolve via local host entries; everything else forwards upstream to Cloudflare.
2. **HTTP traffic** to homelab services hits Caddy on port 80, which reverse-proxies to the appropriate backend container or service.
3. **PXE boot requests** from new machines are matched by dnsmasq's architecture/MAC rules and served boot files via TFTP from `/opt/infra/pxe`.
4. **Raphael Web Runner** traffic reaches `ai-master` (`192.168.1.102`) through the autossh tunnel on port 8090.

### Directory Structure

```
/opt/infra/
├── caddy/
│   ├── config/
│   └── data/
└── pxe/
```

All directories are owned by `maynard:maynard` with mode `0755`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole is the homelab's sole DNS server. |
| **PXE** | Preboot Execution Environment | Allows machines to boot from the network without a local OS — used for provisioning new nodes via net

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:40 AM EST.*
