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

These entries let any device on the LAN reach internal services by friendly hostname without editing `/etc/hosts` on each client.

### 2. Dnsmasq Drop-in Files — PXE Boot & Custom DNS

Pi-hole v6 embeds dnsmasq internally. The playbook enables loading of `/etc/dnsmasq.d/` via `pihole-FTL --config misc.etc_dnsmasq_d true`, then deploys two drop-in files:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches client architectures: BIOS (arch 0), EFI x86-64 (arch 7 and 9)
- Identifies Raspberry Pi clients by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients via `dhcp-boot`
- Logs DHCP activity (`log-dhcp`)

**`05-raphael-dns.conf`** — Adds a DNS record mapping `raphael.home` to `192.168.1.2`.

### 3. Autossh — Persistent SSH Tunnel

An `autossh` tunnel named `raphael-tunnel` maintains a persistent SSH connection from `pihole` to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner. The tunnel runs under the `maynard` user account and auto-reconnects on failure.

### 4. Caddy — Reverse Proxy

Caddy runs as a systemd service (`caddy.service`) on port **80**. Its configuration and data directories live under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories), owned by `maynard`. Caddy is deployed via Docker Compose and serves as the HTTP reverse proxy for internal services.

### 5. TFTP Server — PXE Boot File Delivery

The TFTP server is enabled through the dnsmasq drop-in (`enable-tftp`) and serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images into this directory. Any non-RPi device on the network that PXE-boots will receive `netboot.xyz` from this host.

### 6. Tailscale — VPN Mesh

Tailscale is installed via `apt` and provides WireGuard-based mesh VPN connectivity, allowing the Pi to participate in a private tailnet alongside other homelab nodes.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is provisioned by the Ansible playbook **`pihole.yml`**, which targets `hosts: pihole` with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. Installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) via `apt`
2. Configures Pi-hole FTL upstreams and local DNS hosts using `pihole-FTL --config` CLI commands
3. Deploys dnsmasq drop-in files to `/etc/dnsmasq.d/` and notifies a handler to restart `pihole-FTL`
4. Creates the `/opt/infra/` directory tree owned by `maynard`
5. Downloads PXE boot images

### Key Ports & Services

| Service | Port | Systemd Unit |
|---|---|---|
| Pi-hole FTL (DNS) | 53 (UDP/TCP) | `pihole-FTL.service` |
| Caddy (HTTP) | 80 | `caddy.service` |
| TFTP | 69 (UDP) | via dnsmasq |
| Autossh tunnel | 8090 (local) | autossh process |

### Data Flow

```
Client device (192.168.1.x)
  │
  ├─ DNS query ──► pihole (192.168.1.2:53)
  │                   ├─ Local hosts? → answer from pihole_hosts
  │                   ├─ Blocked? → sinkhole (0.0.0.0)
  │                   └─ Forward → 1.1.1.1 / 1.0.0.1
  │
  ├─ HTTP request ──► pihole (192.168.1.2:80)
  │                   └─ Caddy reverse proxy → upstream service
  │
  ├─ PXE boot ──► pihole (192.168.1.2:69 TFTP)
  │                   └─ netboot.xyz.kpxe / .efi
  │
  └─ SSH tunnel ──► pihole (192.168.1.2:8090)
                      └─ autossh ──► ai-master (192.168.1.102)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:23 AM EST.*
