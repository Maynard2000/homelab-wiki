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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from `192.168.1.2`. Raspberry Pi MAC addresses are tagged separately to avoid x86 PXE boot conflicts.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## Deployment & Wiring

The node is provisioned entirely by the Ansible playbook `pihole.yml` in `~/homelab-iac/playbooks/`. Key tasks:

1. **Package install** — `autossh`, `docker.io`, `docker-compose`, and `tailscale` are installed via apt.
2. **Pi-hole v6 config** — Upstream DNS, local host records, and dnsmasq drop-in loading are set via `pihole-FTL --config` CLI commands (idempotent, `check_mode: false`).
3. **Directory structure** — `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, and `/opt/infra/pxe` are created owned by user `maynard`.
4. **SSH tunnel** — An autossh tunnel (`raphael-tunnel`) forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`).

### Data Flow

```
Client → eth0:53 → pihole-FTL (block/allow)
                  → upstream 1.1.1.1 / 1.0.0.1
Client → eth0:80 → caddy → reverse-proxy → internal services
PXE client → TFTP → /opt/infra/pxe → netboot.xyz images
```

## Drift Status

| Defined | Detected | Drift |
|---------|----------|-------|
| active | active | none |

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected with no future roles planned.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:44 AM EST.*
