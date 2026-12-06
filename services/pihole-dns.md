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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including the Tailscale interface (`dns.listeningMode ALL`), so that VPN-connected devices can also use it for DNS resolution.

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed into `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. This file:

- Matches client architectures (BIOS, EFI x86_64) via DHCP option 67.
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients, pointing them back to `192.168.1.2`.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A single address override:

```
address=/raphael.home/192.168.1.2
```

Any change to these drop-in files triggers a `pihole-FTL` restart via an Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This creates a reliable, self-healing SSH tunnel that keeps the Raphael service accessible locally on port 8090.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured with two key settings:

- **Subnet routing**: The playbook advertises the entire `192.168.1.0/24` LAN route over Tailscale (`tailscale set --advertise-routes=192.168.1.0/24`), allowing remote Tailscale devices to reach all local hosts through the Pi.
- **Tailscale Serve**: HTTPS is enabled on port **8443**, proxying to `http://127.0.0.1:8090` — the local end of the Raphael SSH tunnel. This provides secure mobile access to Raphael's microphone feature from outside the network.

### 5. Docker, Docker Compose & Caddy

Docker and Docker Compose are installed via `apt`. The playbook prepares a directory structure under `/opt/infra/caddy/` (with `data` and `config` subdirectories, owned by user `maynard`) for a Caddy reverse proxy container. This proxy is what makes the five `.home` DNS names resolve to actual application backends.

### 6. TFTP / PXE Boot Server

The `/opt/infra/pxe` directory serves as the TFTP root. The playbook downloads Alpine Linux netboot files into this path. Combined with the dnsmasq PXE configuration, any BIOS or UEFI machine on the network that PXE-boots will be offered `netboot.xyz` — a universal network installer — served directly from the Pi.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is provisioned by a single Ansible playbook: **`pihole.yml`**, targeting the `piole` host with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Data Flow Summary

```
Internet
   │
   ▼
[1.1.1.1 / 1.0.0.1]  ◄── upstream DNS
   ▲
   │ (forwarded queries)
   │
[Pi-hole FTL]  ◄── DNS queries from 192.168.1.0/24 + Tailscale clients
   │
   ├──► Local DNS records (*.home → 192.168.1.2)
   ├──► Dnsmasq drop-ins (PXE, custom addresses)
   │
   ▼
[Caddy Reverse Proxy]  ◄── HTTP/HTTPS requests to *.home
   │
   ├──► jellyfin.home  → Jellyfin backend
   ├──► immich.home    → Immich backend
   ├──► raphael.home   → localhost:8090 (autossh tunnel → ai-master)
   ├──► wiki.home      → Wiki backend
   └──► pihole.home    → Pi-hole admin panel

[Tailscale]
   ├── Advertises 192.168.1.0/24 subnet route
   └── Serves HTTPS :8443 → localhost:8090 (Raphael mic access)

[PXE Boot]
   └── DHCP clients → TFTP from /opt/infra/pxe → netboot.xyz
```

### Key Ports & Services

| Port | Service | Direction |
|---|---|---|
| 53 | Pi-hole DNS (FTL) | Inbound (LAN + Tailscale) |
| 67/68 | DHCP (dnsmasq) | Inbound (LAN) |
| 69 | TFTP (PXE boot) | Inbound (LAN) |
| 8090 | Raphael tunnel (autossh) | Local → ai-master |
| 8443 | Tailscale Serve HTTPS | Inbound (VPN) |

### Systemd & Handlers

The primary systemd unit managed is **`pihole-FTL`**. The Ansible playbook includes a handler that restarts this service whenever dnsmasq drop-in files change, ensuring configuration consistency without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:14 UTC.*
