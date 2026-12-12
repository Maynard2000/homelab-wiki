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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` boot images. Raspberry Pi MAC addresses are explicitly excluded from PXE boot (`tag:!rpi`).
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The dnsmasq configuration in `02-pxe.conf` enables TFTP serving from `/opt/infra/pxe`. It classifies DHCP clients by architecture:

- **BIOS clients** (option 79, arch 0) receive `netboot.xyz.kpxe`.
- **EFI x86_64 clients** (arch 7 or 9) receive `netboot.xyz.efi`.
- **Raspberry Pi devices** (matched by MAC prefix) are excluded from PXE boot to avoid conflicts.

This allows any bare-metal x86 machine on the network to netboot into netboot.xyz for OS installation without physical media.

## Deployment & Automation

The `pihole.yml` Ansible playbook manages this node end-to-end:

- **Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.
- **Pi-hole configuration:** Upstream DNS, local host records, and dnsmasq drop-ins are all set via `pihole-FTL --config` commands and file copies.
- **Directory structure:** `/opt/infra/pxe` and `/opt/infra/caddy/{data,config}` are created owned by user `maynard`.
- **SSH tunnels:** An `autossh` tunnel named `raphael-tunnel` forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`).

## Data Flow Summary

1. **DNS queries** from any device on the LAN hit `192.168.1.2:53`. Pi-hole FTL checks blocklists, resolves local `.home` names, and forwards upstream to Cloudflare.
2. **HTTP requests** to `*.home` hit Caddy on port 80, which reverse-proxies to the appropriate backend service.
3. **PXE boot requests** arrive via DHCP; dnsmasq classifies the client and serves the correct netboot.xyz image over TFTP from `/opt/infra/pxe`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| DNS | Domain Name System | Pi-hole's core function — resolves domain names to IPs while blocking ads/trackers |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used to serve PXE boot images without authentication |
| PXE | Preboot Execution Environment | Allows machines to boot from the network instead of local media |
| FTL | FTLDNS (Faster Than Light DNS) | Pi-hole v6's DNS engine that replaces dnsmasq with a built-in resolver |
| DHCP | Dynamic Host Configuration Protocol | Assigns IPs to devices; extended here with PXE boot options |
| EFI | Extensible Firmware Interface | Modern replacement for BIOS; requires a different boot file (`netboot.xyz.efi`) |
| BIOS | Basic Input/Output System | Legacy firmware; served `netboot.xyz.kpxe` for older hardware |
| TLA | Three-Letter Acronym | General term for shorthand abbreviations like DNS, PXE, etc. |
| IaC | Infrastructure as Code | The Ansible playbook (`pihole.yml`) that declaratively configures this node |
| SSH | Secure Shell | Used for the autossh tunnel forwarding port 8090 to ai-master |
| zram | Compressed RAM-based swap | Provides 2 GB of swap in memory, reducing SD card wear on the Pi |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:18 PM EST.*
