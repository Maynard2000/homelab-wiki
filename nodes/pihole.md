# Node Deep-Dive: pihole

## Overview

`pihole` (`192.168.1.2`) is a Raspberry Pi 4 Model B Rev 1.1 serving as the homelab's DNS sinkhole, reverse proxy, and PXE boot server. It runs on an aarch64 Cortex-A72 (4 cores @ 1.5 GHz) with a 30 GB mmcblk0 card and a 2 GB zram swap. The node is fully active with zero drift between defined and detected state.

## Hardware & Identity

| Property | Value |
|----------|-------|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| Architecture | aarch64 (Cortex-A72, 4 cores) |
| Storage | mmcblk0 (29.7 GB) + zram0 (2 GB) |
| Network | eth0 @ 1000 Mb/s (`dc:a6:32:4d:53:a4`) |
| OS / Init | Linux (systemd) |

## Roles

- **dns-sinkhole** — Blocks ads and trackers network-wide via Pi-hole v6 (FTL engine).
- **reverse-proxy** — Routes `*.home` traffic to internal services via Caddy on port 80.
- **pxe-boot-server** — Serves netboot.xyz PXE images for bare-metal provisioning over TFTP.

## Services & Ports

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| pihole-FTL | 53 (UDP/TCP) | `pihole-FTL.service` | enabled / running |
| caddy | 80 | `caddy.service` | enabled / running |

- **pihole-FTL** listens on UDP/TCP 53. Upstream DNS is set to Cloudflare (`1.1.1.1`, `1.0.0.1`). Local DNS resolves `pihole.home`, `jellyfin.home`, `immich.home`, `raphael.home`, and `wiki.home` all to `192.168.1.2`.
- **caddy** listens on port 80, reverse-proxying requests to internal services based on hostname.

## DNS Configuration

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d/` (enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`). Two custom configs are deployed by the playbook:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi machines. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged and excluded from netboot.xyz boot.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The playbook creates `/opt/infra/pxe` and downloads Alpine Linux netboot images. The dnsmasq drop-in configures DHCP matching for:

- **BIOS clients** (option 77 client-arch 0) → served `netboot.xyz.kpxe`
- **EFI x86_64 clients** (option 77 client-arch 7 or 9) → served `netboot.xyz.efi`

Raspberry Pi devices are explicitly excluded via MAC address matching so they boot their own firmware instead.

## SSH Tunnels

An autossh tunnel named **raphael-tunnel** forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This allows external access to the AI orchestration layer through the pihole node.

## Deployment

All configuration is managed by the `pihole.yml` Ansible playbook, which:

1. Installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`.
2. Enables Pi-hole v6 dnsmasq.d loading and sets upstream DNS.
3. Deploys local DNS host entries for all `*.home` services.
4. Creates `/opt/infra` directory structure owned by user `maynard`.
5. Downloads PXE boot images and deploys dnsmasq drop-in configs.
6. Sets up the autossh tunnel to ai-master.

## Data Flow

```
Client DNS query → pihole-FTL (port 53)
  ├─ Blocked domain → NXDOMAIN (sinkhole)
  ├─ Local *.home → 192.168.1.2
  └─ External → Cloudflare (1.1.1.1 / 1.0.0.1)

HTTP request → caddy (port 80)
  └─ Reverse proxy → internal service by hostname

PXE boot request → DHCP match → TFTP from /opt/infra/pxe
  └─ netboot.xyz image served to BIOS/EFI clients
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| DNS | Domain Name System | Translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. Pi-hole intercepts all DNS queries network-wide. |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used by PXE clients to download boot images. No authentication—just raw file serving over UDP port 69. |
| PXE | Preboot Execution Environment | Lets machines boot from the network instead of a local disk. Essential for provisioning bare-metal nodes without USB drives. |
| FTL | FTLDNS (Faster Than Light DNS) | The core engine inside Pi-hole v6 that handles DNS filtering, DHCP, and TFTP. Replaces the older dnsmasq-only architecture. |
| DHCP | Dynamic Host Configuration Protocol | Assigns IP addresses to devices on the network. Pi-hole's dnsmasq drop-in extends DHCP to serve PXE boot options. |
| TLA: IaC | Infrastructure as Code | The entire pihole configuration lives in `pihole.yml` (Ansible playbook) and `profile_infra.yaml`—no manual SSH changes. |
| TLA: SSH | Secure Shell | Encrypted remote-access protocol. Used here for the autossh tunnel forwarding port 8090 to ai-master. |
| TLA: UDP | User Datagram Protocol | Connectionless transport used by DNS (port 53) and TFTP (port 69). Faster than TCP but no delivery guarantee. |
| TLA: EFI | Extensible Firmware Interface | Modern replacement for BIOS. EFI x86_64 clients need a different boot file (`netboot.xyz.efi`) than legacy BIOS clients. |
| TLA: zram | Compressed RAM Block Device | Provides 2 GB of swap in compressed RAM—critical on a Pi with only an SD card for persistent storage. |
| TLA: NXDOMAIN | Non-Existent Domain | The DNS response Pi-hole returns for blocked ad/tracker domains, telling the client "this domain doesn't exist." |
| TLA: MAC | Media Access Control | Hardware address burned into the network interface. Used to identify Raspberry Pi devices and exclude them from PXE boot. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:12 AM EST.*
