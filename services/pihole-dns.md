# Pi-hole DNS & Network Services

## Hardware Platform

Pi-hole runs on a **Raspberry Pi 4 Model B Rev 1.1** at IP address `192.168.1.2`. The board carries a quad-core ARM Cortex-A72 (aarch64) clocked at 1500 MHz, with a 29.7 GB MMC block device (`mmcblk0`) and 2 GB of zram swap. Networking is handled by the onboard `bcmgenet` Ethernet controller (`eth0`, gigabit, MAC `dc:a6:32:4d:53:a4`); the Wi-Fi radio (`wlan0`, `brcmfmac`) is present but administratively down.

| Attribute | Value |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| CPU | Cortex-A72, 4 cores @ 1500 MHz (aarch64) |
| Storage | 29.7 GB MMC (`mmcblk0`) + 2 GB zram |
| Network | `eth0` — 1000 Mb/s, `bcmgenet` |
| IP Address | `192.168.1.2` |
| Hostname | `pihole` |

---

## What Is Installed & Configured

The Ansible playbook `pihole.yml` provisions the following software stack on this host:

| Component | Purpose |
|---|---|
| **Pi-hole v6 (FTL)** | Network-wide DNS sinkhole and DHCP server |
| **Dnsmasq drop-ins** | PXE boot support and custom DNS records |
| **autossh** | Persistent SSH tunnel to `ai-master` (`192.168.1.102`) |
| **Docker / Docker Compose** | Container runtime for Caddy reverse proxy |
| **Tailscale** | VPN mesh networking, subnet routing, and HTTPS serving |
| **Caddy** | Reverse proxy (directory structure prepared under `/opt/infra/caddy`) |
| **TFTP server** | PXE boot file delivery from `/opt/infra/pxe` |

---

## Service-by-Service Breakdown

### 1. Pi-hole v6 — DNS Sinkhole & Upstream Resolution

Pi-hole's FTL engine acts as the primary DNS resolver for the entire `192.168.1.0/24` network. It forwards unresolved queries to two upstream providers:

- **1.1.1.1** (Cloudflare)
- **1.0.0.1** (Cloudflare secondary)

The playbook configures upstreams and local DNS host records via the `pihole-FTL` CLI:

```
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
pihole-FTL --config dns.hosts '["192.168.1.2 pihole.home", ...]'
```

Five local DNS records are registered, all resolving to the Pi-hole host itself (`192.168.1.2`):

| Hostname | Resolves To |
|---|---|
| `pihole.home` | 192.168.1.2 |
| `jellyfin.home` | 192.168.1.2 |
| `immich.home` | 192.168.1.2 |
| `raphael.home` | 192.168.1.2 |
| `wiki.home` | 192.168.1.2 |

These names point to Pi-hole because a reverse proxy (Caddy) running on the same host fronts the actual application backends.

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including the Tailscale interface (`dns.listeningMode ALL`). This means devices reaching the Pi over the VPN mesh can also use it as their DNS resolver.

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two custom drop-in files are deployed to `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. This file:

- Matches client architectures (BIOS x86, EFI x86_64) via DHCP option 67.
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients, allowing any x86 machine on the network to PXE-boot into the netboot.xyz menu.
- Raspberry Pis are excluded from netboot.xyz PXE (`tag:!rpi`) since they use their own boot mechanism.

**`05-raphael-dns.conf`** — A single additional DNS record:

```
address=/raphael.home/192.168.1.2
```

This reinforces the `raphael.home` resolution at the dnsmasq level, ensuring it resolves even if the FTL host-record cache is flushed.

Any change to these drop-in files triggers a `pihole-FTL` restart via an Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An `autossh` tunnel named **raphael-tunnel** is configured to forward port **8090** to the Raphael Web Runner service on `ai-master` (`192.168.1.102`). The tunnel runs under the `maynard` user account. This allows the Pi to expose a service that actually executes on the more powerful AI workstation.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured with two key settings:

| Setting | Command | Purpose |
|---|---|---|
| Subnet routing | `tailscale set --advertise-routes=192.168.1.0/24` | Lets Tailscale devices reach the entire local network through this Pi |
| HTTPS serve | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` | Exposes the Raphael Web Runner (tunneled on port 8090) over HTTPS on port 8443 for mobile microphone access |

The HTTPS serve configuration is specifically set up so that a mobile device (e.g., a phone running the Raphael interface) can access microphone functionality over a secure HTTPS connection via Tailscale, without needing to be on the local network.

### 5. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed via `apt`. The playbook creates the directory structure for a Caddy reverse proxy:

```
/opt/infra/caddy/
/opt/infra/caddy/data/
/opt/infra/caddy/config/
```

All owned by `maynard:maynard`. Caddy will run as a container and front the `.home` domain services, routing traffic from `pihole.home`, `jellyfin.home`, `immich.home`, `raphael.home`, and `wiki.home` to their respective backend services.

### 6. TFTP / PXE Boot Server

The `/opt/infra/pxe` directory serves as the TFTP root. The playbook downloads Alpine Linux netboot files into this directory. Combined with the `02-pxe.conf` dnsmasq drop-in, this enables any x86 machine on the network to PXE-boot into a netboot.xyz environment.

---

## How It All Wires Together

### Deployment Flow

The entire stack is provisioned by a single Ansible playbook (`pihole.yml`) targeting the `pihole` host with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Data Flow Diagram

```
Internet
    │
    ▼
┌─────────────────────────────────────────────────┐
│  Pi-hole (192.168.1.2)                          │
│                                                 │
│  DNS :53 ──► FTL Engine ──► 1.1.1.1 / 1.0.0.1 │
│  DHCP :67 ──► dnsmasq drop-ins                 │
│  TFTP :69 ──► /opt/infra/pxe (netboot.xyz)     │
│                                                 │
│  Caddy (Docker) ──► reverse proxy for .home     │
│  autossh :8090 ──► ai-master (192.168.1.102)   │
│  Tailscale ──► subnet route + HTTPS :8443      │
└─────────────────────────────────────────────────┘
```

### Key Ports

| Port | Service | Role |
|---|---|---|
| 53 | Pi-hole FTL | DNS resolution (TCP/UDP) |
| 67 | dnsmasq (via FTL) | DHCP server |
| 69 | TFTP | PXE boot file delivery |
| 8090 | autossh tunnel | Raphael Web Runner proxy to ai-master |
| 8443 | Tailscale Serve | HTTPS endpoint for mobile access |

### systemd Units

The primary service unit is **`pihole-FTL`**, which the Ansible handler restarts whenever dnsmasq drop-in files change. This single unit encompasses DNS, DHCP, and TFTP functionality in Pi-hole v6's integrated architecture.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:25 PM EST.*
