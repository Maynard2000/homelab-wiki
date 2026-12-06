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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including `tailscale0`, so that VPN-connected devices can use it as a resolver.

### 2. Dnsmasq Drop-in Files — PXE Boot & Custom DNS

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE network boot support. This file:

- Classifies DHCP clients by architecture (BIOS, EFI x86-64) using `dhcp-match` rules.
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables a TFTP server rooted at `/opt/infra/pxe`.
- Serves **netboot.xyz** PXE binaries (`netboot.xyz.kpxe` for BIOS, `netboot.xyz.efi` for UEFI) to all non-RPi clients, enabling flexible OS installation over the network.
- Provides a "Raspberry Pi Boot" PXE prompt/service for Pi devices.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A single DNS override:

```
address=/raphael.home/192.168.1.2
```

This ensures `raphael.home` resolves to the Pi-hole host at the dnsmasq level, reinforcing the Pi-hole FTL host record.

### 3. Autossh Tunnels — Remote Access to Raphael

A persistent SSH tunnel named `raphael-tunnel` is established from the Pi-hole host to `ai-master` (`192.168.1.102`), forwarding local port **8090**. This tunnel gives the Pi-hole host access to the **Raphael Web Runner** service running on the AI master node. The tunnel runs under the `maynard` user account.

### 4. Tailscale — VPN, Subnet Routing & HTTPS

Three Tailscale configurations are applied:

| Configuration | Command | Purpose |
|---|---|---|
| Listen on all interfaces | `pihole-FTL --config dns.listeningMode ALL` | DNS queries from Tailscale peers reach Pi-hole |
| Advertise subnet route | `tailscale set --advertise-routes=192.168.1.0/24` | Tailscale peers can reach the entire local network through this Pi |
| HTTPS serve on :8443 | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` | Exposes the Raphael tunnel (port 8090) over HTTPS on port 8443 for mobile microphone access |

The subnet route advertisement is significant: it turns the Pi-hole into a **Tailscale subnet router**, allowing any device on the Tailscale network to reach `192.168.1.x` addresses through this host.

### 5. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed. The directory structure under `/opt/infra/caddy/` (with `data` and `config` subdirectories) is prepared for a Caddy reverse proxy container. Caddy fronts the local `.home` services (Jellyfin, Immich, Wiki, etc.), routing traffic from port 80/443 to the appropriate backend containers.

### 6. TFTP / PXE Boot Infrastructure

The directory `/opt/infra/pxe` serves as the TFTP root. Combined with the dnsmasq PXE configuration, this allows any BIOS or UEFI machine on the network to PXE-boot into **netboot.xyz**, a menu-driven network installer. Raspberry Pi devices are excluded from netboot.xyz and instead receive a dedicated "Raspberry Pi Boot" service.

---

## Deployment & Wiring

### Ansible Playbook Flow

The entire configuration is managed by `playbooks/pihole.yml`, targeting the `pihole` host group with `become: true` (root privileges). Secrets are loaded from `vars/secrets.yml`.

| Step | Task | Mechanism |
|---|---|---|
| 1 | Install packages | `apt`: autossh, docker.io, docker-compose, tailscale |
| 2 | Enable dnsmasq.d loading | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS | `pihole-FTL --config dns.upstreams` |
| 4 | Set local DNS hosts | `pihole-FTL --config dns.hosts` |
| 5 | Deploy dnsmasq drop-ins | `ansible.builtin.copy` → `/etc/dnsmasq.d/` |
| 6 | Create directory structure | `/opt/infra/{caddy,pxe}` owned by `maynard` |
| 7 | Set listening mode | `pihole-FTL --config dns.listeningMode ALL` |
| 8 | Advertise Tailscale route | `tailscale set --advertise-routes=192.168.1.0/24` |
| 9 | Configure Tailscale Serve | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` |

### Key Ports & Data Flows

| Port | Service | Direction |
|---|---|---|
| **53** | Pi-hole DNS (FTL) | Inbound from LAN + Tailscale |
| **67/68** | DHCP (dnsmasq) | Inbound from LAN |
| **69** | TFTP (PXE boot) | Inbound from LAN |
| **8090** | Raphael tunnel (autossh) | Outbound to `ai-master:192.168.1.102` |
| **8443** | Tailscale Serve HTTPS | Inbound via Tailscale → localhost:8090 |

### Service Restart

A handler named `Restart pihole-FTL` restarts the `pihole-FTL` systemd unit whenever dnsmasq drop-in files change, ensuring configuration changes take effect immediately.

### Network Topology Summary

```
LAN Devices ──► Pi-hole (192.168.1.2)
                  ├── DNS resolution ──► Cloudflare (1.1.1.1 / 1.0.0.1)
                  ├── DHCP + PXE ──► netboot.xyz (TFTP)
                  ├── Caddy reverse proxy ──► local .home services
                  ├── autossh tunnel ──► ai-master (192.168.1.102:8090)
                  └── Tailscale subnet router ──► 192.168.1.0/24
                       └── HTTPS :8443 ──► Raphael mobile access
```

This host is the DNS backbone, DHCP server, PXE boot source, and VPN gateway for the homelab — a single Raspberry Pi serving as the network's front door.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:28 UTC.*
