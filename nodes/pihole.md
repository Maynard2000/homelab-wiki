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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi machines. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged separately to avoid PXE hijacking.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## Deployment & Wiring

The node is provisioned entirely by the Ansible playbook `~/homelab-iac/playbooks/pihole.yml`, which targets `hosts: pihole` with `become: true`. Key deployment steps:

1. **Package install** — `apt` installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`.
2. **Pi-hole v6 config** — Upstream DNS and local DNS host records are set via `pihole-FTL --config` CLI commands (not legacy `dnsmasq.conf`).
3. **dnsmasq drop-ins** — Custom `.conf` files are copied to `/etc/dnsmasq.d/` and trigger a `pihole-FTL` restart via handler notification.
4. **Directory structure** — `/opt/infra/`, `/opt/infra/caddy/{data,config}`, and `/opt/infra/pxe` are created owned by user `maynard`.
5. **SSH tunnels** — An `autossh` tunnel (`raphael-tunnel`) forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`).

### Data Flow

```
Client → eth0:53 → pihole-FTL (blocklist check)
                      ├─ allowed → upstream 1.1.1.1 / 1.0.0.1
                      └─ blocked → 0.0.0.0 (sinkhole)

Client → eth0:80 → caddy → reverse-proxy → internal service
```

PXE boot flow: a BIOS/EFI client broadcasts DHCP → `pihole-FTL` matches architecture tags → serves `netboot.xyz.kpxe` or `.efi` via TFTP from `/opt/infra/pxe` at `192.168.1.2`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:48 PM EST.*
