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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` boot images. Raspberry Pi MAC addresses are explicitly excluded from netboot.xyz boot (`tag:!rpi`).
- **`05-raphael-dns.conf`** — Adds a local DNS entry mapping `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The `02-pxe.conf` dnsmasq drop-in configures:

- **TFTP root**: `/opt/infra/pxe` (owned by user `maynard`)
- **Client matching**: BIOS (option 79 arch 0), EFI x86_64 (arch 7 and 9)
- **Boot files**: `netboot.xyz.kpxe` for BIOS, `netboot.xyz.efi` for EFI
- **Raspberry Pi exclusion**: MAC prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67` are tagged `rpi` and excluded from netboot.xyz boot

## Deployment & Automation

The `pihole.yml` Ansible playbook manages this node end-to-end:

1. **Package installation** — Installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`.
2. **Pi-hole v6 configuration** — Sets upstream DNS, local DNS hosts, and enables `/etc/dnsmasq.d` loading via `pihole-FTL --config` commands.
3. **dnsmasq drop-ins** — Deploys `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart on change.
4. **Directory structure** — Creates `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` owned by `maynard`.
5. **SSH tunnels** — Configures an `autossh` tunnel (`raphael-tunnel`) forwarding port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`).

## Data Flow

```
Client DNS query → pihole-FTL (:53) → blocklist check → upstream (1.1.1.1)
Client HTTP *.home → caddy (:80) → reverse-proxy to internal service
Bare-metal PXE boot → DHCP → TFTP (:69) → /opt/infra/pxe → netboot.xyz
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| DNS | Domain Name System | Core service — translates hostnames to IPs; Pi-hole intercepts all queries |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used for PXE boot file delivery (no auth, UDP-based) |
| PXE | Preboot Execution Environment | Allows bare-metal machines to boot from network without local media |
| FTL | FTLDNS (Faster Than Light DNS) | Pi-hole v6's DNS engine handling filtering, DHCP, and DNS resolution |
| DHCP | Dynamic Host Configuration Protocol | Assigns IPs and boot parameters to clients on the local network |
| EFI | Extensible Firmware Interface | Modern replacement for BIOS; requires a different boot file (`netboot.xyz.efi`) |
| BIOS | Basic Input/Output System | Legacy firmware; matched by client-arch 0 for PXE boot |
| TLA | Three-Letter Acronym | General term for shorthand abbreviations like those in this table |
| zram | Compressed RAM block device | Provides 2 GB swap in RAM (no SD card wear) on this Pi |
| IaC | Infrastructure as Code | The Ansible playbook (`pihole.yml`) that defines and deploys this node's config |
| SSH | Secure Shell | Encrypted remote access; also used for autossh tunneling to ai-master |
| MAC | Media Access Control (address) | Hardware identifier used to distinguish Pi devices from x86 PXE clients |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:43 AM EST.*
