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

These entries let any device on the LAN reach internal services by friendly hostname without hardcoding IPs.

### 2. Dnsmasq Drop-In Files

Pi-hole v6 embeds dnsmasq, and the playbook enables loading of `/etc/dnsmasq.d/` via `pihole-FTL --config misc.etc_dnsmasq_d true`. Two drop-in files are deployed:

- **`02-pxe.conf`** — Configures PXE boot support. It matches client architectures (BIOS, EFI x86_64), identifies Raspberry Pi MAC address ranges to exclude them from generic PXE boot, enables TFTP from `/opt/infra/pxe`, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` to non-Pi clients.
- **`05-raphael-dns.conf`** — Adds an explicit dnsmasq address record for `raphael.home` pointing to `192.168.1.2`.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), forwarding local port **8090** to the Raphael Web Runner service. The tunnel user is `maynard`.

### 4. Caddy Reverse Proxy

Caddy runs as a systemd service (`caddy.service`) on port **80**. Its configuration and data directories live under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories), owned by user `maynard`. Caddy is deployed via Docker Compose.

### 5. TFTP Server for PXE Boot

The TFTP server is enabled through the dnsmasq drop-in (`enable-tftp`, `tftp-root=/opt/infra/pxe`). The playbook downloads Alpine Linux netboot files into `/opt/infra/pxe` to support bare-metal provisioning.

### 6. Tailscale VPN

Tailscale is installed via `apt` and provides mesh VPN connectivity, allowing the Pi to be reached securely from outside the LAN.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Ports & Services

| Service | Port | Systemd Unit |
|---|---|---|
| Pi-hole FTL (DNS) | 53 | `pihole-FTL.service` |
| Caddy (HTTP) | 80 | `caddy.service` |
| TFTP | 69 | (via dnsmasq) |
| autossh tunnel | 8090 | (autossh process) |

### Data Flow

1. **DNS queries** from any LAN device hit `192.168.1.2:53`. Pi-hole checks its blocklist and local host records first; unresolved queries go upstream to Cloudflare.
2. **PXE boot requests** arrive on the LAN; dnsmasq matches the client architecture and MAC, then directs the client to fetch boot images via TFTP from `/opt/infra/pxe`.
3. **HTTP traffic** to `*.home` domains hits Caddy on port 80, which reverse-proxies to the appropriate backend service.
4. **Raphael tunnel**: autossh maintains a persistent SSH connection to `ai-master` (`192.168.1.102`), exposing port 8090 locally for the Raphael Web Runner.

### Directory Structure

```
/opt/infra/
├── caddy/
│   ├── data/
│   └── config/
└── pxe/
```

All directories are owned by `maynard:maynard` with mode `0755`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. Pi-hole is the network's DNS resolver. |
| **FTL** | Fast Telephony Tools (Pi-hole's core engine) | The daemon that handles DNS filtering, query logging, and upstream forwarding on the Pi. |
| **PXE** | Preboot Execution Environment | Lets machines boot from the network without a local OS — used here to provision bare-metal hardware via netboot.xyz. |
| **TFTP** | Trivial File Transfer Protocol | A minimal file-transfer protocol used by PXE clients to download boot images. Runs on port 69. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IP addresses to devices on the LAN. The dnsmasq drop-in extends DHCP responses with PXE boot directives. |
| **MAC** | Media Access Control | A hardware address burned into a network interface. Used in `dhcp-mac` rules to identify Raspberry Pi devices and exclude them from generic PXE boot. |
| **EFI** | Extensible Firmware Interface | Modern replacement for BIOS; the PXE config serves a separate EFI boot file (`netboot.xyz.efi

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:08 AM EST.*
