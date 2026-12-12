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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` boot images. Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are tagged `rpi` and excluded from x86 netboot to avoid conflicts.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2` via a dnsmasq address override.

## PXE Boot Server

The playbook downloads Alpine Linux netboot images and places them under `/opt/infra/pxe`. The dnsmasq PXE configuration uses `dhcp-boot` directives to serve:

- `netboot.xyz.kpxe` — for BIOS clients (client-arch 0)
- `netboot.xyz.efi` — for UEFI x86_64 clients (client-arch 7 or 9)

TFTP is enabled via `enable-tftp` with `tftp-root=/opt/infra/pxe`. A PXE prompt is configured for Raspberry Pi boot scenarios.

## Reverse Proxy & Directory Structure

Caddy serves as the reverse proxy on port 80. The playbook creates the following directory layout under `/opt/infra/`, owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy root
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/caddy/config/` — Caddyfile and TLS config
- `/opt/infra/pxe/` — PXE boot image storage

## SSH Tunnels

An autossh tunnel named `raphael-tunnel` is configured to forward port 8090, providing access to the Raphael Web Runner on the ai-master node (`192.168.1.102`). The tunnel runs under user `maynard`.

## Deployment & Automation

The entire node is provisioned via the `pihole.yml` Ansible playbook targeting `hosts: pihole` with `become: true`. Key deployment steps:

1. **Package install** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Pi-hole v6 config** — Upstream DNS, local DNS hosts, and dnsmasq.d loading enabled via `pihole-FTL --config` CLI commands.
3. **Drop-in files** — Custom dnsmasq configs deployed to `/etc/dnsmasq.d/` with a handler to restart `pihole-FTL` on change.
4. **Directory scaffolding** — `/opt/infra/` tree created with correct ownership.
5. **PXE images** — Netboot.xyz images downloaded to `/opt/infra/pxe/`.

Secrets are loaded from `../vars/secrets.yml`. The playbook references `family_apps_ip` (`192.168.1.10`) and `ai_master_ip` (`192.168.1.102`) for upstream proxy targets.

## Drift Status

Per `profile_infra.yaml`, the node reports **zero drift**: all three defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are detected and active. Both services (`pihole-FTL` on port 53, `caddy` on port 80) are defined as enabled and detected as running. No future roles or services are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| DNS | Domain Name System | Core service — pihole resolves all `.home` hostnames for the lab |
| PXE | Preboot Execution Environment | Allows bare-metal machines to boot over the network without physical media |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used to deliver PXE boot images to clients |
| UEFI | Unified Extensible Firmware Interface | Modern firmware standard; pihole serves EFI boot files for x86_64 clients |
| BIOS | Basic Input/Output System | Legacy firmware; pihole also serves kpxe images for older hardware |
| FTL | FTLDNS (Faster Than Light DNS) | The core DNS engine inside Pi-hole v6 that handles filtering and resolution |
| MAC | Media Access Control | Hardware address used to identify and tag Raspberry Pi devices in DHCP rules |
| SSH | Secure Shell | Encrypted remote access protocol; used for autossh tunnels to ai-master |
| IaC | Infrastructure as Code | The Ansible playbook (`pihole.yml`) defines the entire node state declaratively |
| zram | Compressed RAM Block Device | Provides 2 GB of compressed swap on the SD card, reducing wear and improving performance |
| aarch64 | 64-bit ARM Architecture | The CPU architecture of the Raspberry Pi 4; determines which binaries and images are compatible |
| TLA (general) | Three-Letter Acronym | Shorthand convention used throughout homelab docs for brevity |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:55 AM EST.*
