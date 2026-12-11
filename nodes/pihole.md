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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi clients. Raspberry Pi MAC addresses are explicitly excluded from netboot.xyz boot to allow their own boot flow.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The playbook downloads Alpine Linux netboot images into `/opt/infra/pxe`. The dnsmasq configuration uses DHCP option matching to distinguish client architectures:

- **BIOS clients** (option 79, arch 0) → served `netboot.xyz.kpxe`
- **EFI x86_64 clients** (arch 7 or 9) → served `netboot.xyz.efi`
- **Raspberry Pi clients** (matched by MAC prefix) → excluded from netboot.xyz, served a custom "Raspberry Pi Boot" prompt instead

## Additional Packages & Tunnels

The playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. An autossh tunnel named **raphael-tunnel** forwards port 8090 to the Raphael Web Runner on ai-master (`192.168.1.102`), running under the `maynard` user.

## Directory Structure

All infrastructure data lives under `/opt/infra/`, owned by user `maynard`:

- `/opt/infra/caddy/` — Caddyfile, data, and config directories
- `/opt/infra/pxe/` — PXE boot images served via TFTP

## Deployment

The entire node is provisioned by the `pihole.yml` Ansible playbook targeting `hosts: pihole` with `become: true`. Key variables include the Pi-hole IP (`192.168.1.2`), upstream DNS servers, local DNS host entries, dnsmasq drop-in configs, and autossh tunnel definitions. Secrets are loaded from `../vars/secrets.yml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| DNS | Domain Name System | Core service — translates hostnames to IPs network-wide |
| PXE | Preboot Execution Environment | Lets bare-metal machines boot from the network without physical media |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used by PXE to download boot images |
| DHCP | Dynamic Host Configuration Protocol | Assigns IPs and boot parameters to clients on the LAN |
| FTL | FTLDNS (Faster Than Light DNS) | Pi-hole v6's DNS engine that replaces dnsmasq internally |
| TLA | Three-Letter Acronym | General term for shorthand abbreviations like these |
| zram | Compressed RAM swap | Provides 2 GB of swap in memory, critical for a Pi with limited SD storage |
| aarch64 | 64-bit ARM architecture | The CPU instruction set of the Raspberry Pi 4 |
| EFI | Extensible Firmware Interface | Modern UEFI boot standard; EFI clients need a different boot file than BIOS |
| BIOS | Basic Input/Output System | Legacy firmware interface; requires `netboot.xyz.kpxe` instead of EFI |
| IaC | Infrastructure as Code | The Ansible playbook approach — node config is version-controlled and reproducible |
| SSH | Secure Shell | Encrypted remote access protocol used for tunnels and management |
| TLA (autossh) | Auto-restarting SSH | Maintains persistent tunnels that survive network drops |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:27 AM EST.*
