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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from `192.168.1.2`. Raspberry Pi MAC addresses are tagged separately to avoid receiving x86 boot images.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

Upstream DNS servers and local host records are set declaratively via `pihole-FTL --config` CLI commands in the playbook, ensuring idempotent re-application on every run.

## Directory Structure

The playbook creates the following layout under `/opt/infra`, owned by user `maynard`:

- `/opt/infra` — root of infrastructure assets
- `/opt/infra/caddy` — Caddy binary and working directory
- `/opt/infra/caddy/data` — Caddy certificate and runtime data
- `/opt/infra/caddy/config` — Caddyfile and configuration
- `/opt/infra/pxe` — PXE boot images (netboot.xyz)

## Deployment & Wiring

Everything is provisioned by a single Ansible playbook: `~/homelab-iac/playbooks/pihole.yml`.

**Key playbook steps:**

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — Cloudflare resolvers (`1.1.1.1`, `1.0.0.1`).
4. **Set local DNS hosts** — Five `*.home` records pointing to `192.168.1.2`.
5. **Deploy dnsmasq drop-ins** — PXE and Raphael DNS configs copied to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart on change.
6. **Create directory structure** — `/opt/infra/{caddy,caddy/data,caddy/config,pxe}`.
7. **Download Alpine Linux** — Base image for containerized workloads.
8. **Configure autossh tunnels** — An SSH tunnel (`raphael-tunnel`) forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`).

**Data flow:**

```
Client device → eth0:53 → pihole-FTL (ad-block + DNS)
                              ↓ upstream: 1.1.1.1 / 1.0.0.1
Client device → eth0:80 → Caddy (reverse proxy)
                              ↓ routes to internal *.home services
Bare-metal client → TFTP → /opt/infra/pxe → netboot.xyz
```

## Installed Packages

Beyond Pi-hole and Caddy, the playbook installs:

- **autossh** — Maintains persistent SSH tunnels (e.g., port 8090 → ai-master).
- **docker.io / docker-compose** — Container runtime for future workloads.
- **tailscale** — Mesh VPN connectivity for remote access.

## Drift Status

| Defined | Detected | Drift |
|---------|----------|-------|
| active | active | none |

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected. Both services (`pihole-FTL`, `caddy`) are enabled and running with no discrepancies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:42 PM EST.*
