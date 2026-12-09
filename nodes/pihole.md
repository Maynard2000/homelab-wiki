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

## Directory Structure

The playbook creates the following layout under `/opt/infra`, owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy binary and working directory
- `/opt/infra/caddy/data/` — Caddy certificate and runtime data
- `/opt/infra/caddy/config/` — Caddyfile and configuration
- `/opt/infra/pxe/` — PXE boot images (netboot.xyz)

## Installed Packages

The playbook installs via `apt`:

- `autossh` — Maintains persistent SSH tunnels
- `docker.io` / `docker-compose` — Container runtime
- `tailscale` — Mesh VPN connectivity

## SSH Tunnels

An autossh tunnel named **raphael-tunnel** is configured on port **8090**, providing an SSH tunnel to the Raphael Web Runner on the ai-master node (`192.168.1.102`).

## Deployment & Wiring

The entire node is provisioned by the Ansible playbook `~/homelab-iac/playbooks/pihole.yml`. The playbook:

1. Installs required system packages (autossh, docker, tailscale).
2. Enables Pi-hole v6's `/etc/dnsmasq.d` drop-in loading.
3. Sets upstream DNS servers to Cloudflare via `pihole-FTL --config dns.upstreams`.
4. Configures local DNS host entries via `pihole-FTL --config dns.hosts`.
5. Deploys custom dnsmasq drop-in files (PXE, Raphael DNS) and notifies a handler to restart `pihole-FTL`.
6. Creates the `/opt/infra` directory tree for Caddy and PXE assets.
7. Downloads Alpine Linux and PXE boot images into `/opt/infra/pxe`.

Key IP references used in the playbook:

| Role | IP Address |
|------|------------|
| pihole (this node) | `192.168.1.2` |
| family_apps | `192.168.1.10` |
| ai_master | `192.168.1.102` |

All traffic flows through this node for DNS resolution. Clients on the network point to `192.168.1.2` as their DNS server; Pi-hole filters requests against blocklists, forwards allowed queries to Cloudflare upstream, and resolves local `.home` names from its host table. Caddy sits alongside on port 80, intercepting HTTP requests and proxying them to the appropriate internal service based on the requested hostname.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:32 AM EST.*
