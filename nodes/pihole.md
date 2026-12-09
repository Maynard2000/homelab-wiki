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

Upstream DNS resolvers are set to Cloudflare (`1.1.1.1`, `1.0.0.1`) via `pihole-FTL --config dns.upstreams`.

## Directory Layout

The playbook creates the following directory tree under `/opt/infra`, owned by user `maynard`:

- `/opt/infra` — root of infrastructure assets
- `/opt/infra/caddy` — Caddy binary and working directory
- `/opt/infra/caddy/data` — Caddy certificate and runtime data
- `/opt/infra/caddy/config` — Caddyfile and configuration
- `/opt/infra/pxe` — PXE boot images (netboot.xyz)

## Installed Packages

The playbook installs via `apt`:

- **autossh** — persistent SSH tunnel management
- **docker.io** + **docker-compose** — container runtime
- **tailscale** — mesh VPN connectivity

## Deployment & Wiring

Everything on this node is provisioned by a single Ansible playbook: `~/homelab-iac/playbooks/pihole.yml`. The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`.

**Task flow:**

1. Install system packages (autossh, docker, tailscale).
2. Enable Pi-hole v6 drop-in directory loading (`misc.etc_dnsmasq_d true`).
3. Set upstream DNS servers and local DNS host records via `pihole-FTL --config` CLI.
4. Deploy custom dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`) to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart on change.
5. Create the `/opt/infra` directory structure for Caddy and PXE assets.
6. Download Alpine Linux and PXE boot images into `/opt/infra/pxe`.

**Data flow:** Client devices on the network use `192.168.1.2` as their DNS resolver. Pi-hole intercepts queries, blocks known ad/tracker domains, and forwards the rest to Cloudflare. For `*.home` hostnames, Caddy on port 80 terminates HTTP and reverse-proxies to the appropriate backend service. PXE clients on the network receive DHCP offers with boot file references pointing back to `192.168.1.2` over TFTP.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:03 PM EST.*
