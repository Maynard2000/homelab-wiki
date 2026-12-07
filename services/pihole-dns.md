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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including `tailscale0`, so that VPN-connected devices can also use it as a resolver:

```
pihole-FTL --config dns.listeningMode ALL
```

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed into `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. This file:

- Matches client architectures (BIOS x86, EFI x86_64) via DHCP option 67.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi` so they are excluded from generic netboot.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients, pointing them back to `192.168.1.2`.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A single additional DNS record:

```
address=/raphael.home/192.168.1.2
```

Any change to these files triggers a `pihole-FTL` restart via an Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An `autossh` tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This creates a local endpoint at `127.0.0.1:8090` on the Pi-hole host.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured with two key settings:

| Setting | Command | Purpose |
|---|---|---|
| Subnet route | `tailscale set --advertise-routes=192.168.1.0/24` | Lets Tailscale peers reach the entire LAN through this node |
| HTTPS serve | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` | Exposes the Raphael tunnel on port 8443 with TLS for mobile microphone access |

The `tailscale serve` command proxies HTTPS traffic on port **8443** to the local autossh tunnel on port **8090**, providing secure external access to the Raphael web runner.

### 5. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed via `apt`. The playbook creates the directory structure for a Caddy reverse proxy under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories), owned by user `maynard`. Caddy fronts the `.home` domain services so that all five DNS records resolve to this single host and are routed to the correct backend.

### 6. TFTP / PXE Boot Server

The TFTP server is enabled through dnsmasq (not a standalone daemon). Boot files are served from `/opt/infra/pxe`, owned by `maynard`. The playbook also downloads Alpine Linux netboot assets into this directory.

---

## How It Is Deployed & Wired Together

### Deployment Mechanism

Everything is provisioned by a single Ansible playbook: **`pihole.yml`**, targeting the `pihole` host group with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Key Ports & Data Flows

| Port | Service | Direction | Notes |
|---|---|---|---|
| 53 | Pi-hole FTL (DNS) | Inbound from LAN + Tailscale | Primary resolver for 192.168.1.0/24 |
| 67 | DHCP (dnsmasq) | Inbound from LAN | Includes PXE options |
| 69 | TFTP (dnsmasq built-in) | Inbound from LAN | Serves PXE boot files from `/opt/infra/pxe` |
| 8090 | autossh tunnel | Local → ai-master:8090 | Raphael Web Runner |
| 8443 | Tailscale Serve (HTTPS) | Inbound via Tailscale | Proxies to 127.0.0.1:8090 |

### systemd Unit

The sole service unit managed by the playbook is **`pihole-FTL`**. It is restarted by an Ansible handler whenever dnsmasq drop-in files change. All other services (autossh, Tailscale, Docker) are enabled through their own package defaults or runtime commands.

### Request Flow Summary

1. A LAN device queries `wiki.home` → Pi-hole resolves it to `192.168.1.2`.
2. The request hits Caddy (reverse proxy) on the same host, which routes to the correct backend container.
3. For Raphael specifically, a Tailscale peer connects on port **8443** → Tailscale Serve proxies to `127.0.0.1:8090` → autossh tunnels to `ai-master:8090`.
4. A bare-metal machine PXE-booting on the network receives a DHCP offer with TFTP next-server `192.168.1.2`, then downloads `netboot.xyz.kpxe` or `.efi` from `/opt/infra/pxe`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:36 PM EST.*
