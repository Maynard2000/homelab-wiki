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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from `192.168.1.2`. Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are tagged to skip x86 PXE boot.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## Directory Layout

The playbook creates the following directory tree under `/opt/infra`, owned by user `maynard`:

- `/opt/infra` — root of all infrastructure assets
- `/opt/infra/caddy` — Caddy binary and working directory
- `/opt/infra/caddy/data` — Caddy certificate and runtime data
- `/opt/infra/caddy/config` — Caddyfile and configuration
- `/opt/infra/pxe` — TFTP root for PXE boot images

## Deployment

The node is provisioned entirely by the Ansible playbook `~/homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole` with `become: true`. Key tasks in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config dns.upstreams`.
4. **Set local DNS hosts** — Five `*.home` records via `pihole-FTL --config dns.hosts`.
5. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
6. **Create directory structure** — Ensures `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` exist with correct ownership.

Secrets are loaded from `../vars/secrets.yml`. The playbook also configures an autossh tunnel (`raphael-tunnel` on port 8090) to the Raphael Web Runner on `ai-master` (`192.168.1.102`).

## Data Flow Summary

```
Client device
  → DNS query → pihole-FTL :53 (UDP/TCP)
    → ad/tracker blocklist check
    → local hosts (pihole.home, etc.) → 192.168.1.2
    → upstream fallback → 1.1.1.1 / 1.0.0.1

HTTP request → caddy :80
  → reverse-proxy by hostname → internal service

PXE boot (BIOS/EFI x86) → TFTP → /opt/infra/pxe/netboot.xyz.*

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:56 PM EST.*
