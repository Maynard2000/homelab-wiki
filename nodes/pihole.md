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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi machines. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged separately to receive a Pi-specific boot prompt.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The PXE subsystem uses dnsmasq's built-in TFTP to serve netboot.xyz images from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images and configures DHCP boot tags:

- **BIOS clients** (option 79 client-arch 0) → `netboot.xyz.kpxe`
- **EFI x86_64 clients** (client-arch 7 or 9) → `netboot.xyz.efi`
- **Raspberry Pi clients** (matched by MAC) → separate boot path with "Raspberry Pi Boot" prompt

This enables bare-metal OS provisioning for any x86_64 machine on the network without physical media.

## Reverse Proxy (Caddy)

Caddy runs as a systemd service on port 80, routing `*.home` requests to the appropriate backend. The directory structure under `/opt/infra/caddy/` holds Caddy's data and config, owned by the `maynard` user.

## SSH Tunnels

The playbook installs `autossh` and configures a tunnel named **raphael-tunnel** that forwards port 8090 to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This exposes the AI assistant's web interface through the Pi-hole node.

## Deployment & Automation

The entire node is provisioned via the `pihole.yml` Ansible playbook targeting `hosts: pihole` with `become: true`. Key tasks include:

- Installing packages: `autossh`, `docker.io`, `docker-compose`, `tailscale`
- Enabling Pi-hole v6's `/etc/dnsmasq.d` drop-in loading
- Setting upstream DNS and local host records via `pihole-FTL --config`
- Deploying dnsmasq drop-in files with a handler to restart `pihole-FTL`
- Creating the `/opt/infra` directory tree for Caddy and PXE assets
- Downloading netboot images for PXE serving

The node's state is tracked in `profile_infra.yaml` with defined/detected/future role and service tracking. Current drift is **none** — all defined services are running as expected.

## Additional Software

The playbook also installs Docker and Tailscale on the node, enabling containerized workloads and mesh VPN connectivity. The `family_apps_ip` (`192.168.1.10`) is referenced in playbook variables, likely for reverse-proxy upstream routing to family-facing applications.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole acts as the network's DNS resolver. |
| **PXE** | Preboot Execution Environment | Allows machines to boot from the network without a local OS or USB drive. Used here for bare-metal provisioning. |
| **TFTP** | Trivial File Transfer Protocol | Lightweight file transfer used by PXE clients to download boot images. dnsmasq serves these from `/opt/infra/pxe`. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IP addresses and boot parameters to clients. The `02-pxe.conf` uses DHCP tags to direct different clients to different boot files. |
| **FTL** | FTLDNS (Faster Than Light DNS) | Pi-hole v6's core engine that handles DNS filtering, caching, and DHCP. Runs as `pihole-FTL.service`. |
| **IaC** | Infrastructure as Code | The entire node configuration is defined in Ansible playbooks and YAML profiles, enabling reproducible, version-controlled deployments. |
| **SSH** | Secure Shell | Encrypted remote access protocol. Used for the autossh tunnel exposing port 8090 from ai-master. |
| **VPN** | Virtual Private Network | Tailscale provides encrypted mesh networking between nodes, installed on this Pi. |
| **zram** | Compressed RAM Block Device | A 2 GB compressed swap in RAM, reducing wear on the SD card. Critical for extending mmcblk0 lifespan. |
| **aarch64** | 64-bit ARM Architecture | The CPU instruction set of the Raspberry Pi 4. Determines which binaries and Docker images are compatible. |
| **MAC** | Media Access Control | Hardware address of a network interface. Used in `02-pxe.conf` to identify Raspberry Pi clients by MAC prefix. |
| **EFI** | Extensible Firmware Interface | Modern replacement for BIOS. EFI x86_64 clients (arch 7/9) get `netboot.xyz.efi` instead of the legacy `.kpxe` file. |
| **BIOS** | Basic Input/Output System | Legacy firmware interface. Clients with client-arch 0 receive the `netboot.xyz.kpxe` boot

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:00 PM EST.*
