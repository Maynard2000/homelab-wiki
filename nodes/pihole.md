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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi machines. Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are tagged separately and receive a "Raspberry Pi Boot" prompt instead.
- **`05-raphael-dns.conf`** — Adds a local DNS override mapping `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The PXE subsystem uses dnsmasq's built-in TFTP server rooted at `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images and netboot.xyz bootloaders into this directory. Client architecture is detected via DHCP option 93 (client-arch):

- **Arch 0** → BIOS clients receive `netboot.xyz.kpxe`
- **Arch 7 / 9** → EFI x86_64 clients receive `netboot.xyz.efi`

Raspberry Pi devices are excluded from netboot.xyz and get their own boot path.

## SSH Tunnels

An autossh tunnel named `raphael-tunnel` forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This allows external access to the AI orchestration layer through the Pi-hole node.

## Deployment & Wiring

The `pihole.yml` Ansible playbook manages this node end-to-end:

1. **Package install** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Pi-hole config** — Upstream DNS, local host overrides, and dnsmasq drop-in files are set via `pihole-FTL --config` CLI commands and file copies.
3. **Directory scaffolding** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` created under user `maynard`.
4. **PXE images** — Alpine and netboot.xyz files downloaded to `/opt/infra/pxe`.
5. **Tunnel** — autossh tunnel established for port 8090 → ai-master.

All services are managed by systemd and set to `enabled` state, ensuring they survive reboots. The node's drift status is **none** — defined intent matches detected reality exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| DNS | Domain Name System | Core service — pihole resolves all `.home` names for the lab |
| PXE | Preboot Execution Environment | Lets bare-metal machines boot from the network without physical media |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used by dnsmasq to serve PXE bootloaders |
| FTL | FTLDNS (Faster Than Light DNS) | Pi-hole v6's DNS engine that replaces dnsmasq internally |
| DHCP | Dynamic Host Configuration Protocol | Assigns IPs and delivers PXE boot instructions to clients |
| EFI | Extensible Firmware Interface | Modern UEFI boot standard; pihole serves EFI-specific bootloaders |
| BIOS | Basic Input/Output System | Legacy firmware; pihole also serves BIOS clients via PXE |
| IaC | Infrastructure as Code | The entire pihole config is declarative via Ansible playbooks |
| SSH | Secure Shell | Used for encrypted tunneling between nodes |
| zram | Compressed RAM-backed swap | Provides 2 GB swap on the Pi without wearing the SD card |
| aarch64 | 64-bit ARM architecture | The Pi 4's CPU architecture; affects binary/package selection |
| TLA | Three-Letter Acronym | General term for shorthand abbreviations used in technical docs |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:28 AM EST.*
