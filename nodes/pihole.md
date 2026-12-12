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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi devices. Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are tagged separately and receive a "Raspberry Pi Boot" prompt instead.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The playbook downloads Alpine Linux netboot images and places them under `/opt/infra/pxe`. The dnsmasq drop-in configures:

- **DHCP matching**: BIOS clients (option 79 arch 0) get `netboot.xyz.kpxe`; EFI x86_64 clients (arch 7 or 9) get `netboot.xyz.efi`.
- **TFTP root**: `/opt/infra/pxe`, owned by user `maynard`.
- **Raspberry Pi exclusion**: MAC-based tagging ensures Pis are not sent x86 netboot images.

## SSH Tunnels

An autossh tunnel named `raphael-tunnel` forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This provides remote access to the AI orchestration interface from the local network.

## Directory Structure

The playbook creates the following layout under `/opt/infra/`:

- `/opt/infra/caddy/` — Caddy binary and configuration
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/caddy/config/` — Caddyfile and TLS config
- `/opt/infra/pxe/` — PXE boot images served via TFTP

All directories are owned by user `maynard`.

## Deployment & Automation

The entire node is provisioned via the `pihole.yml` Ansible playbook targeting `hosts: pihole` with `become: true`. Key tasks include:

- Installing `autossh`, `docker.io`, `docker-compose`, and `tailscale`
- Configuring Pi-hole v6 upstream DNS and local host entries via CLI commands
- Deploying dnsmasq drop-in configs with a handler to restart `pihole-FTL` on change
- Creating the `/opt/infra` directory tree
- Downloading Alpine Linux netboot images for PXE

The node's state is tracked in `profile_infra.yaml` with defined/detected/future role and service tracking. Drift is reported as `none`, confirming the playbook and live state are in sync.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| DNS | Domain Name System | Core service — translates hostnames to IPs; Pi-hole intercepts all queries |
| PXE | Preboot Execution Environment | Allows bare-metal machines to boot from network without local media |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used to deliver PXE boot images |
| DHCP | Dynamic Host Configuration Protocol | Assigns IPs and boot parameters; extended here with PXE matching |
| FTL | FTLDNS (Faster Than Light DNS) | Pi-hole v6's DNS engine handling blocking, caching, and forwarding |
| TLA | Three-Letter Acronym | N/A — defined for glossary completeness |
| IaC | Infrastructure as Code | The `pihole.yml` playbook and `profile_infra.yaml` make this node reproducible |
| SSH | Secure Shell | Used for tunneling and remote management |
| UDP | User Datagram Protocol | Transport for DNS queries (port 53/UDP) |
| TCP | Transmission Control Protocol | Transport for DNS over TCP and HTTP (port 80) |
| zram | Compressed RAM Swap | 2 GB compressed swap on the SD card, reducing write wear |
| MAC | Media Access Control | Hardware address used to identify Raspberry Pi devices in DHCP rules |
| EFI | Extensible Firmware Interface | Modern boot firmware standard; EFI clients get `.efi` boot images |
| BIOS | Basic Input/Output System | Legacy firmware; BIOS clients get `.kpxe` boot images |
| VLAN | Virtual Local Area Network | Not used on this node, but relevant to homelab segmentation |
| TLA | Three-Letter Acronym | N/A |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:14 PM EST.*
