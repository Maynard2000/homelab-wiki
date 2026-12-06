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

- Matches client architectures (BIOS, EFI x86_64) via DHCP option 67.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients, pointing them back to `192.168.1.2`.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A redundant local DNS override ensuring `raphael.home` resolves to `192.168.1.2` at the dnsmasq level.

Any change to these files triggers a `pihole-FTL` restart via an Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This creates a resilient, auto-reconnecting SSH tunnel so that services running on `ai-master` are reachable locally on `127.0.0.1:8090`.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured with two key settings:

- **Subnet routing**: `tailscale set --advertise-routes=192.168.1.0/24` — this makes the Pi-hole host a subnet router, allowing Tailscale clients on remote networks to reach the entire local LAN through it.
- **HTTPS serving**: `tailscale serve --bg --https=8443 http://127.0.0.1:8090` — Tailscale's built-in reverse proxy terminates TLS on port **8443** and forwards traffic to the local autossh tunnel on port 8090. This provides secure mobile access (e.g., Raphael's microphone interface) from anywhere via the Tailscale network.

### 5. Docker, Docker Compose & Caddy

The playbook installs `docker.io` and `docker-compose` via apt. A directory structure is prepared under `/opt/infra/caddy` (with `data/` and `config/` subdirectories, owned by user `maynard`) for a Caddy reverse proxy container. The Caddy instance fronts the `.home` domain services, routing requests from the Pi-hole IP to the appropriate backend containers or tunnels.

### 6. TFTP / PXE Boot Infrastructure

The directory `/opt/infra/pxe` serves as the TFTP root. The playbook downloads Alpine Linux netboot images into this path. Combined with the dnsmasq PXE configuration, any BIOS or UEFI machine on the network that PXE-boots will receive a netboot.xyz loader, enabling OS installation without physical media.

---

## How It All Wires Together

### Deployment Mechanism

Everything is provisioned by the Ansible playbook **`pihole.yml`**, targeting the `pihole` host with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. Installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`).
2. Configures Pi-hole FTL via CLI commands (upstreams, hosts, listening mode, dnsmasq.d loading).
3. Copies dnsmasq drop-in files and notifies a handler to restart `pihole-FTL`.
4. Creates the `/opt/infra` directory tree.
5. Sets up Tailscale routes and serve configuration.

### Port & Data Flow Summary

| Port | Service | Direction | Purpose |
|---|---|---|---|
| 53 | Pi-hole FTL | Inbound (all interfaces) | DNS resolution for LAN + Tailscale |
| 67 | dnsmasq (FTL) | Inbound | DHCP + PXE boot |
| 69 | TFTP | Inbound | PXE file delivery from `/opt/infra/pxe` |
| 8090 | autossh tunnel | Local → ai-master | Raphael Web Runner proxy |
| 8443 | Tailscale Serve | Inbound (Tailscale) | HTTPS → localhost:8090 |

### Request Flow Example

A device on the LAN resolves `wiki.home` → Pi-hole returns `192.168.1.2` → the device sends an HTTP/HTTPS request to the Pi-hole → Caddy (reverse proxy) routes it to the correct backend. For remote access, a Tailscale client hits `pihole` on port 8443 → Tailscale Serve terminates TLS → forwards to `127.0.0.1:8090` → autossh tunnel delivers traffic to `ai-master`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:26 UTC.*
