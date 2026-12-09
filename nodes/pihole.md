# Node Deep-Dive: pihole

## Overview

`pihole` (`192.168.1.2`) is a Raspberry Pi 4 Model B Rev 1.1 serving as the homelab's DNS sinkhole, reverse proxy, and PXE boot server. It runs on an aarch64 Cortex-A72 (4 cores @ 1.5 GHz) with a 30 GB mmcblk0 card and a 2 Gb zram swap. The node is fully active with zero drift between defined and detected state.

## Hardware & Identity

| Property | Value |
|----------|-------|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| Architecture | aarch64 (Cortex-A72, 4 cores) |
| Storage | mmcblk0 (29.7 GB) + zram0 (2 GB) |
| Network | eth0 @ 1000 Mb/s (`dc:a6:32:4d:53:a4`) |
| OS / Init | Linux (systemd) |

## Roles

- **dns-sinkhole** — Blocks ads/trackers network-wide via Pi-hole v6 (FTL engine).
- **reverse-proxy** — Routes `*.home` traffic to internal services via Caddy on port 80.
- **pxe-boot-server** — Serves netboot.xyz PXE images for bare-metal provisioning over TFTP.

## Services & Ports

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled / running |
| caddy | 80 | `caddy.service` | enabled / running |

- **pihole-FTL** listens on UDP/TCP 53. Upstream DNS is set to Cloudflare (`1.1.1.1`, `1.0.0.1`). Local DNS resolves `pihole.home`, `jellyfin.home`, `immich.home`, `raphael.home`, and `wiki.home` all to `192.168.1.2`.
- **caddy** listens on port 80, reverse-proxying requests to internal services based on hostname.

## DNS Configuration

Pi-hole v6 is configured to load drop-in files from `/etc/dnsmasq.d/` (enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`). Two custom configs are deployed by the playbook:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from `192.168.1.2`. Raspberry Pi MACs are excluded from PXE boot.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## Deployment (Ansible Playbook: `pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and pulls secrets from `../vars/secrets.yml`. Key tasks:

1. **Package install** — `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Pi-hole v6 config** — Sets upstream DNS, local DNS hosts, and enables dnsmasq.d loading via CLI commands.
3. **dnsmasq drop-ins** — Copies PXE and DNS config files to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart on change.
4. **Directory structure** — Creates `/opt/infra`, `/opt/infra/caddy/{data,config}`, `/opt/infra/pxe` owned by user `maynard`.
5. **Alpine Linux download** — Fetches Alpine 3.x for PXE boot media.
6. **autossh tunnels** — Deploys systemd tunnel units under `/etc/systemd/system/`. One tunnel (`raphael-tunnel`) forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`).

## Data Flow

```
Client DNS query → pihole-FTL :53
  ├─ Blocked (ad/tracker) → NXDOMAIN
  ├─ Local host (e.g. wiki.home) → 192.168.1.2
  └─ External → upstream (1.1.1.1 / 1.0.0.1)

HTTP request → caddy :80
  └─ Reverse proxy → internal service (jellyfin, immich, raphael, wiki)

PXE client → DHCP (pihole-FTL) → TFTP :69 (/opt/infra/pxe)
  └─ netboot.xyz image → bare-metal OS install
```

## Drift Status

| Defined | Detected | Drift |
|---------|----------|-------|
| active | active | none |

All three roles (dns-sinkhole, reverse-proxy, pxe-boot-server) are both defined and detected. No future roles are planned.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:00 AM EST.*
