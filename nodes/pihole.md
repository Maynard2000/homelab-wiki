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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi machines. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged separately to avoid receiving x86 boot images.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The playbook creates `/opt/infra/pxe` and downloads Alpine Linux netboot images. dnsmasq's `dhcp-boot` directive hands out:

- `netboot.xyz.kpxe` for BIOS clients (client-arch 0)
- `netboot.xyz.efi` for UEFI x86_64 clients (client-arch 7 or 9)

Raspberry Pi devices are explicitly excluded (`tag:!rpi`) since they use their own boot protocol.

## Installed Packages

The Ansible playbook (`pihole.yml`) installs:

- **autossh** — Maintains persistent SSH tunnels with automatic reconnection
- **docker.io** and **docker-compose** — Container runtime
- **tailscale** — Mesh VPN for zero-trust remote access

## SSH Tunnels

An autossh tunnel named `raphael-tunnel` forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`), running under the `maynard` user. This allows the Pi to act as a gateway to internal AI services.

## Directory Layout

| Path | Purpose |
|------|---------|
| `/opt/infra` | Root infra directory (owned by `maynard`) |
| `/opt/infra/caddy` | Caddy config and data |
| `/opt/infra/pxe` | PXE boot images served via TFTP |

## Deployment

The entire node is provisioned via the Ansible playbook `pihole.yml`, which targets `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`. The playbook is idempotent—Pi-hole config commands use `check_mode: false` and `changed_when` guards to avoid unnecessary restarts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| DNS | Domain Name System | Translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. Pi-hole intercepts all DNS queries network-wide. |
| PXE | Preboot Execution Environment | Lets a bare-metal machine boot from the network instead of a local disk—critical for provisioning new nodes without physical media. |
| TFTP | Trivial File Transfer Protocol | A minimal, connectionless file protocol used by PXE clients to download boot images. No authentication, just raw speed. |
| FTL | FTLDNS (Faster Than Light DNS) | The core engine inside Pi-hole v6 that handles DNS filtering, caching, and DHCP. Replaces the older dnsmasq-only architecture. |
| TLA (general) | Three-Letter Acronym | A shorthand convention for technical terms—useful for quick reference in documentation and ops runbooks. |
| zram | Compressed RAM Block Device | A 2 GB swap partition compressed in memory. Extends the Pi's limited RAM without wearing out the SD card. |
| SSH | Secure Shell | Encrypted remote-login protocol. Used here for both management access and autossh tunnel forwarding. |
| VLAN | Virtual Local Area Network | (Not currently configured on this node, but relevant if segmenting IoT traffic from the homelab LAN in future.) |
| UEFI | Unified Extensible Firmware Interface | Modern replacement for BIOS. The PXE config serves a separate `.efi` boot file for UEFI clients. |
| MAC | Media Access Control (address) | A unique hardware identifier burned into each network interface. Used here to distinguish Raspberry Pi devices from x86 machines in DHCP. |
| IaC | Infrastructure as Code | The Ansible playbook and YAML profiles that define this node's desired state—enabling reproducible, version-controlled deployments. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:08 PM EST.*
