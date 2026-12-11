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

## PXE Boot Server

The playbook downloads Alpine Linux netboot images into `/opt/infra/pxe`. The dnsmasq drop-in configures:

- DHCP matching for BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) clients.
- TFTP root at `/opt/infra/pxe` serving `netboot.xyz.kpxe` and `netboot.xyz.efi`.
- Raspberry Pi devices are excluded from netboot.xyz and get their own boot prompt.

## Reverse Proxy & Directory Structure

Caddy is configured via files under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories), all owned by user `maynard`. The playbook creates this full directory tree:

- `/opt/infra/` — root infrastructure directory
- `/opt/infra/caddy/` — Caddyfile and configuration
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/caddy/config/` — Caddy persistent config
- `/opt/infra/pxe/` — PXE boot images

## SSH Tunnels

An `autossh` tunnel named **raphael-tunnel** is configured to forward port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`), using user `maynard`. This provides remote access to the AI orchestration layer from the pihole node.

## Installed Packages

The playbook installs the following via `apt`:

- **autossh** — auto-reconnecting SSH tunnels
- **docker.io** — container runtime
- **docker-compose** — multi-container orchestration
- **tailscale** — mesh VPN for remote access

## Deployment & Wiring

The entire node is provisioned by the `pihole.yml` Ansible playbook, which:

1. Installs system packages (autossh, docker, tailscale).
2. Enables Pi-hole v6's `/etc/dnsmasq.d/` drop-in loading.
3. Sets upstream DNS to Cloudflare via `pihole-FTL --config dns.upstreams`.
4. Registers local DNS host entries via `pihole-FTL --config dns.hosts`.
5. Deploys custom dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`).
6. Creates the `/opt/infra/` directory tree for Caddy and PXE.
7. Downloads Alpine Linux netboot images for PXE booting.
8. Configures the autossh tunnel to ai-master on port 8090.

The node's state is tracked in `profile_infra.yaml` with defined/detected/future role and service tracking. Current drift is **none** — all defined services are running as expected.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| DNS | Domain Name System | Pi-hole's core function — resolves domain names to IPs while blocking ads/trackers |
| PXE | Preboot Execution Environment | Lets bare-metal machines boot from the network; pihole serves netboot.xyz images via TFTP |
| TFTP | Trivial File Transfer Protocol | Lightweight protocol used to deliver PXE boot files to clients |
| FTL | FTLDNS (Faster Than Light DNS) | Pi-hole v6's DNS engine that replaces dnsmasq internally |
| IaC | Infrastructure as Code | The entire node is defined in Ansible playbooks and YAML profiles |
| SSH | Secure Shell | Used for remote access and tunneling between nodes |
| UDP | User Datagram Protocol | One of the two transport protocols Pi-hole listens on (port 53) |
| TCP | Transmission Control Protocol | The other transport protocol Pi-hole listens on (port 53) |
| MAC | Media Access Control | Hardware address used to identify Raspberry Pi devices for PXE exclusion |
| BIOS | Basic Input/Output System | Legacy firmware interface; PXE config matches BIOS clients (arch 0) |
| EFI | Extensible Firmware Interface | Modern firmware replacing BIOS; PXE config matches EFI x86_64 clients |
| VLAN | Virtual Local Area Network | Not used here, but relevant to network segmentation concepts |
| VPN | Virtual Private Network | Tailscale provides encrypted mesh VPN access to the node |
| zram | Compressed RAM block device | Provides 2 GB swap in RAM, reducing SD card wear on the Pi |
| drift | State divergence | Defined vs. detected mismatch; pihole currently has zero drift |
| DHCP | Dynamic Host Configuration Protocol | Pi-hole's dnsmasq also serves DHCP for PXE boot matching |
| TLA | Three-Letter Acronym | This section's purpose — defining shorthand terms for clarity |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:30 PM EST.*
