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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi machines. Raspberry Pi MAC addresses are explicitly excluded from netboot.xyz boot to avoid conflicts.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2` so the Raphael web runner is reachable via the reverse proxy.

## PXE Boot Server

The `02-pxe.conf` dnsmasq drop-in configures:

- **TFTP root**: `/opt/infra/pxe` (owned by user `maynard`)
- **Client matching**: BIOS (option 79 arch 0), EFI x86_64 (arch 7 and 9)
- **Exclusions**: Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from netboot.xyz boot
- **Boot files**: `netboot.xyz.kpxe` for BIOS, `netboot.xyz.efi` for UEFI clients

This allows any x86_64 machine on the network to PXE-boot into the netboot.xyz menu for OS installation or rescue without physical media.

## Reverse Proxy & Tunnels

Caddy on port 80 handles hostname-based routing for `*.home` services. The playbook also deploys an **autossh tunnel** (`raphael-tunnel`) forwarding port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`), allowing remote access to the AI orchestration interface through the Pi.

## Deployment

The node is provisioned via the `pihole.yml` Ansible playbook, which:

1. Installs packages: `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. Enables Pi-hole v6 dnsmasq drop-in loading
3. Configures upstream DNS and local host records via `pihole-FTL --config`
4. Deploys custom dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`)
5. Creates `/opt/infra` directory structure for Caddy and PXE assets
6. Sets up autossh tunnels for remote service access

The `profile_infra.yaml` confirms zero drift — all defined roles and services match detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| DNS | Domain Name System | Pi-hole intercepts all DNS queries to block ads/trackers and resolve local `.home` names |
| PXE | Preboot Execution Environment | Lets bare-metal machines boot from the network without USB/DVD |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used by PXE to download boot images |
| UEFI | Unified Extensible Firmware Interface | Modern BIOS replacement; EFI clients need a different boot file |
| FTL | Fast Telephony Tools | Pi-hole v6's core DNS engine that replaces dnsmasq internally |
| IaC | Infrastructure as Code | The entire node config is declarative in Ansible playbooks and YAML profiles |
| TLA (autossh) | Automated SSH | Maintains persistent SSH tunnels that auto-reconnect if dropped |
| zram | Compressed RAM swap | Provides 2 GB swap in RAM (no SD card wear) — critical for Pi longevity |
| MAC | Media Access Control (address) | Hardware identifier used to distinguish Pi clients from x86 PXE clients |
| TLD | Top-Level Domain | `.home` is the local TLD resolved only by Pi-hole's local DNS records |
| UDP/TCP | User/Transmission Control Protocol | DNS uses both; port 53 must be open on both for full resolution |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:56 AM EST.*
