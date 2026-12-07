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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including the Tailscale interface (`dns.listeningMode ALL`), so VPN clients can reach it as a DNS resolver.

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed into `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. This file:

- Classifies DHCP clients by architecture (BIOS x86, EFI x86-64) using `dhcp-match` rules.
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) to non-RPi clients, allowing any x86 machine on the network to PXE-boot into the netboot.xyz menu.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A redundant DNS record ensuring `raphael.home` resolves to `192.168.1.2` at the dnsmasq level.

Any change to these files triggers a `Restart pihole-FTL` handler via systemd.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner service on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This creates a resilient, auto-reconnecting SSH tunnel so that local services on Pi-hole can reach the Raphael application running on ai-master.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale serves three roles on this host:

| Role | Command / Config |
|---|---|
| **Subnet routing** | `tailscale set --advertise-routes=192.168.1.0/24` — makes the entire LAN reachable over the Tailscale mesh |
| **HTTPS serving** | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` — exposes the Raphael tunnel (port 8090) as a Tailscale-managed HTTPS endpoint on port 8443, providing TLS for mobile microphone access |
| **DNS listener** | Pi-hole FTL listens on `tailscale0` (via `listeningMode ALL`), so remote VPN clients can use Pi-hole as their DNS resolver |

### 5. Docker, Docker Compose & Caddy

The playbook installs `docker.io` and `docker-compose` via apt and prepares the directory tree under `/opt/infra/caddy` (with `data/` and `config/` subdirectories), all owned by user `maynard`. This structure is ready for a Caddy reverse proxy container that fronts the `.home` service names.

### 6. TFTP / PXE Boot Server

The directory `/opt/infra/pxe` is created and owned by `maynard`. The playbook downloads Alpine Linux netboot files into this path. Combined with the dnsmasq PXE configuration, this enables bare-metal provisioning of new machines on the network.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook **`pihole.yml`**, which targets `hosts: pihole` with `become: true` (root). It reads secrets from `../vars/secrets.yml` and uses hardware metadata from `homelab-iac/hardware/pihole.yaml`.

### Key Ports & Data Flows

| Port | Service | Direction | Purpose |
|---|---|---|---|
| **53** | Pi-hole FTL | Inbound (all interfaces) | DNS queries from LAN and Tailscale clients |
| **67/68** | dnsmasq (in FTL) | Inbound | DHCP requests from network clients |
| **69** | TFTP | Inbound | PXE boot file delivery |
| **8090** | autossh tunnel | Outbound → ai-master | Forwards to Raphael Web Runner |
| **8443** | Tailscale Serve | Inbound (VPN) | HTTPS endpoint for mobile mic access |

### Request Flow Examples

1. **LAN device resolves `wiki.home`** → query hits Pi-hole on port 53 → FTL returns `192.168.1.2` → client connects to Caddy reverse proxy → Caddy routes to the wiki backend.

2. **Mobile device accesses Raphael** → connects via Tailscale to `https://<node>:8443` → Tailscale Serve proxies to `127.0.0.1:8090` → autossh tunnel delivers traffic to `ai-master:8090`.

3. **New x86 machine PXE-boots** → DHCP request hits Pi-hole → dnsmasq matches BIOS/EFI tag → TFTP serves `netboot.xyz` from `/opt/infra/pxe` → machine boots into netboot.xyz menu.

### Systemd & Handlers

The `pihole-FTL` systemd unit is the core service. The playbook's handler restarts it whenever dnsmasq drop-in files change, ensuring configuration consistency. All `pihole-FTL --config` commands are idempotent — they use `changed_when` guards to avoid unnecessary restarts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:27 PM EST.*
