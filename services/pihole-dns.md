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

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`), which enables the custom configurations below.

### 2. Dnsmasq Drop-In Configurations

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches client architectures: BIOS (`option:client-arch,0`), EFI x86-64 (`option:client-arch,7` and `9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and tags them as `rpi`
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients via `dhcp-boot`
- Pi devices get a custom "Raspberry Pi Boot" prompt instead

**`05-raphael-dns.conf`** — Additional DNS record:

- Maps `raphael.home` → `192.168.1.2`

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker container and listens on **port 80** via `caddy.service`. Its configuration and data live under `/opt/infra/caddy/` (owned by user `maynard`). It acts as the homelab's reverse proxy, routing HTTP traffic to internal services by hostname.

### 4. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding **port 8090** for the Raphael Web Runner. The tunnel user is `maynard`.

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide WireGuard-based mesh VPN connectivity, allowing secure access to the homelab from outside the local network.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server (enabled via dnsmasq's `enable-tftp` directive) serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images for network booting new machines.

---

## How It's Wired Together

### Deployment Flow

The entire stack is provisioned by `pihole.yml`, an Ansible playbook targeting `hosts: pihole` with `become: true` (root privileges). It reads secrets from `../vars/secrets.yml` and uses these key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Pi-hole FTL | 53 | UDP/TCP (DNS) |
| Caddy | 80 | TCP (HTTP) |
| TFTP | 69 | UDP |
| autossh tunnel | 8090 | TCP (SSH fwd) |

### Data Flow

1. **DNS queries** from any device on `192.168.1.0/24` hit Pi-hole on port 53. Known hosts resolve locally; everything else forwards upstream to Cloudflare.
2. **HTTP requests** to `*.home` domains hit Caddy on port 80, which reverse-proxies to the appropriate backend service.
3. **PXE boot** requests from new machines are matched by dnsmasq rules in `02-pxe.conf`, which directs clients to download boot images via TFTP from `/opt/infra/pxe`.
4. **Raphael Web Runner** traffic reaches `ai-master` (`192.168.1.102`) through the persistent autossh tunnel on port 8090.

### Directory Structure

```
/opt/infra/
├── caddy/
│   ├── data/
│   └── config/
└── pxe/
```

All directories are owned by user `maynard` with mode `0755`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable names (like `wiki.home`) to IP addresses. Pi-hole is the homelab's DNS server. |
| **PXE** | Preboot Execution Environment | Allows machines to boot from the network without a local OS — critical for provisioning new homelab nodes. |
| **TFTP** | Trivial File Transfer Protocol | Simple UDP file transfer used by PXE to deliver boot images. No authentication, just raw file serving. |
| **FTL** | FT

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:24 AM EST.*
