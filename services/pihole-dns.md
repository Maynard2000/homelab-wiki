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

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches client architectures: BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and tags them as `rpi` to exclude them from generic PXE boot
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` for BIOS clients and `netboot.xyz.efi` for EFI clients (non-RPi only)
- Logs DHCP activity (`log-dhcp`)

**`05-raphael-dns.conf`** — Custom DNS record:

- Maps `raphael.home` → `192.168.1.2`

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker container managed via Docker Compose. It listens on **port 80** via the systemd unit `caddy.service`. Configuration and data directories live under `/opt/infra/caddy/` (owned by user `maynard`).

### 4. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding **port 8090** for the Raphael Web Runner. The tunnel user is `maynard`.

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide WireGuard-based mesh VPN connectivity, allowing the Pi to participate in a private network overlay with other homelab nodes.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server (enabled via dnsmasq's `enable-tftp`) serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images into this directory.

---

## How It's Wired Together

### Deployment Flow

The entire stack is provisioned by a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

Key deployment steps:

1. **Package install** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt
2. **Pi-hole v6 config** — upstreams, local hosts, dnsmasq.d loading enabled via `pihole-FTL --config` CLI
3. **Dnsmasq drop-ins** — copied to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart via handler
4. **Directory structure** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` created with ownership `maynard`
5. **PXE images** — Alpine Linux netboot files downloaded to `/opt/infra/pxe`
6. **Tunnels & containers** — autossh tunnel and Caddy container configured

### Port & Service Map

| Service | Port | Unit / Runtime |
|---|---|---|
| Pi-hole FTL (DNS) | 53 (UDP/TCP) | `pihole-FTL.service` |
| Caddy (HTTP) | 80 | `caddy.service` (Docker) |
| autossh tunnel | 8090 → `ai-master` | systemd service |
| TFTP | 69 (UDP) | dnsmasq built-in |

### Data Flow

- **DNS queries** from any device on `192.168.1.0/24` hit Pi-hole on port 53. Local `.home` names resolve directly; everything else forwards upstream to Cloudflare.
- **PXE boot requests** from BIOS/EFI machines are matched by dnsmasq, which directs them to TFTP on port 69 for netboot.xyz images. Raspberry Pis are excluded by MAC tag.
- **HTTP traffic** to `.home` domains hits Caddy on port 80, which reverse-proxies to the appropriate backend.
- **Raphael Web Runner** traffic tunnels through autossh on port 8090 to `ai-master` (`192.168.1.102`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole is the homelab's DNS server. |
| **PXE** | Preboot Execution Environment | Lets machines boot from the network instead of a local disk. Pi-hole's dnsmasq config enables PXE for lab provisioning. |
| **TFTP** | Trivial File Transfer Protocol | A minimal file-transfer protocol used during PXE

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:11 PM EST.*
