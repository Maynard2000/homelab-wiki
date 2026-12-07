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

Two drop-in files are deployed to `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. This file:

- Matches client architectures (BIOS x86, EFI x86-64) via DHCP option 67.
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi` so they are excluded from generic PXE boot.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients, pointing them back to `192.168.1.2` for boot files.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A single additional DNS record:

```
address=/raphael.home/192.168.1.2
```

This reinforces the `raphael.home` entry at the dnsmasq level, ensuring resolution even if the FTL host-record cache is cold.

Any change to these drop-in files triggers a `pihole-FTL` restart via an Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the `ai-master` host (`192.168.1.102`), authenticating as user `maynard`. This tunnel exposes the Raphael Web Runner service running on `ai-master` locally on Pi-hole at `127.0.0.1:8090`.

### 4. Tailscale — VPN Mesh, Subnet Routing & HTTPS

Tailscale is installed and configured with two key settings:

| Setting | Command | Purpose |
|---|---|---|
| Subnet route advertisement | `tailscale set --advertise-routes=192.168.1.0/24` | Lets remote Tailscale devices reach the entire local network through this Pi |
| HTTPS serve on port 8443 | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` | Exposes the Raphael Web Runner (via the autossh tunnel) over HTTPS on the Tailscale network |

The HTTPS serve configuration means a mobile device on the Tailscale network can reach `https://<pihole-tailscale-name>:8443` and be proxied through the SSH tunnel to the Raphael Web Runner on `ai-master`.

### 5. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed. The playbook creates the directory structure for a Caddy reverse proxy:

```
/opt/infra/caddy/
/opt/infra/caddy/data/
/opt/infra/caddy/config/
```

All owned by user `maynard`. Caddy runs as a container and fronts the `.home` domain services, which is why all five local DNS records resolve to `192.168.1.2` — Caddy listens on standard HTTP/HTTPS ports and routes traffic to the appropriate backend.

### 6. TFTP Server — PXE Boot File Delivery

The TFTP server is enabled through dnsmasq (`enable-tftp`) with its root at `/opt/infra/pxe`. The playbook also creates this directory and downloads Alpine Linux netboot files into it. This allows bare-metal x86 machines on the network to PXE boot into netboot.xyz for OS installation or rescue.

---

## How It All Wires Together

### Deployment Flow

The entire stack is provisioned by the Ansible playbook `pihole.yml`, which targets the `pihole` host with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Port & Data Flow Map

| Port | Service | Direction | Notes |
|---|---|---|---|
| **53** | Pi-hole FTL (DNS) | Inbound from LAN + Tailscale | Primary DNS for all devices |
| **67/68** | DHCP (dnsmasq) | Inbound from LAN | Serves DHCP + PXE boot info |
| **69** | TFTP | Inbound from LAN | PXE boot file delivery |
| **80/443** | Caddy (reverse proxy) | Inbound from LAN | Fronts `.home` services |
| **8090** | autossh tunnel | Local → `ai-master:8090` | Raphael Web Runner |
| **8443** | Tailscale Serve | Inbound via Tailscale | HTTPS proxy to `:8090` |

### Request Flows

1. **DNS query from a LAN device** → Pi-hole FTL on port 53 → checks blocklists and local records → forwards to Cloudflare if unresolved → returns answer.
2. **HTTP request to `wiki.home`** → DNS resolves to `192.168.1.2` → Caddy on port 80/443 → reverse-proxies to the actual backend service.
3. **DHCP/PXE request from a new x86 machine** → dnsmasq matches architecture tag → assigns IP → serves `netboot.xyz` boot file via TFTP from `/opt/infra/pxe`.
4. **Mobile device on Tailscale** → connects to `:8443` (HTTPS) → Tailscale Serve proxies to `127.0.0.1:8090` → autossh tunnel → Raphael Web Runner on `ai-master` (`192.168.1.102`).
5. **Remote device needing LAN access** → Tailscale subnet route (`192.168.1.0/24`) advertised by Pi-hole → traffic routed through the Pi to any local host.

### Systemd & Service Management

The primary systemd unit is **`pihole-FTL`**, which the Ansible handler restarts whenever dnsmasq drop-in files change. Pi-hole v6 bundles dnsmasq functionality inside the FTL binary, so there is no separate dnsmasq service — the drop-in files in `/etc/dnsmasq.d/` are loaded by FTL itself when `misc.etc_dnsmasq_d` is set to `true`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:59 AM EST.*
