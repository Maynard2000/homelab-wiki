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

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi machines. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged separately to avoid receiving x86 boot images.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2`.

## PXE Boot Server

The playbook creates `/opt/infra/pxe` and downloads Alpine Linux netboot images. The dnsmasq PXE logic works as follows:

1. A client broadcasts a DHCP request.
2. dnsmasq inspects `option:client-arch` — `0` = BIOS, `7`/`9` = EFI x86_64.
3. If the client MAC does **not** match a Raspberry Pi prefix, it is served `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) via TFTP from `192.168.1.2`.
4. Raspberry Pi clients receive a custom PXE prompt ("Raspberry Pi Boot") instead.

## SSH Tunnels

An `autossh` tunnel named **raphael-tunnel** forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This allows external access to the AI orchestration layer through the Pi-hole node.

## Deployment & Automation

The entire node is provisioned by the Ansible playbook `pihole.yml`, which:

1. Installs packages: `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. Enables Pi-hole v6 drop-in loading and sets upstream DNS servers.
3. Deploys local DNS host entries for all `*.home` services.
4. Copies dnsmasq drop-in configs (`02-pxe.conf`, `05-raphael-dns.conf`).
5. Creates the `/opt/infra` directory tree (caddy, caddy/data, caddy/config, pxe) owned by user `maynard`.
6. Downloads PXE boot images into `/opt/infra/pxe`.
7. Sets up the autossh tunnel to `ai-master`.

The node's state is tracked in `profile_infra.yaml` with defined/detected/future role and service entries. Current drift is **none** — all defined services are running and match intent.

## Data Flow Summary

- **DNS queries** from any device on the LAN → `pihole` port 53 → Pi-hole FTL filters against blocklists → forwards allowed queries upstream to Cloudflare → returns resolved IP.
- **HTTP requests** to `*.home` → `pihole` port 80 → Caddy reverse-proxies to the appropriate backend service.
- **PXE boot** from bare-metal x86 machines → DHCP broadcast → dnsmasq matches arch tag → TFTP serves netboot.xyz image from `/opt/infra/pxe`.
- **AI tunnel** → `autossh` on port 8090 → SSH tunnel to `ai-master` (`192.168.1.102`) → Raphael Web Runner.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| DNS | Domain Name System | Translates human-readable hostnames (e.g., `wiki.home`) into IP addresses; Pi-hole intercepts all DNS to filter ads/trackers. |
| PXE | Preboot Execution Environment | Lets machines boot from the network instead of a local disk — essential for provisioning bare-metal nodes without USB drives. |
| TFTP | Trivial File Transfer Protocol | Lightweight, connectionless file transfer used by PXE clients to download boot images; no authentication needed. |
| DHCP | Dynamic Host Configuration Protocol | Assigns IP addresses and boot parameters to clients on the network; dnsmasq (inside Pi-hole) handles this alongside DNS. |
| FTL | FTLDNS (Faster Than Light DNS) | The core engine of Pi-hole v6 that performs DNS filtering, caching, and query logging. |
| SSH | Secure Shell | Encrypted remote-access protocol; used here for the autossh tunnel to `ai-master`. |
| IaC | Infrastructure as Code | The Ansible playbook (`pihole.yml`) declares the entire node configuration in code, enabling reproducible, version-controlled deployments. |
| zram | Compressed RAM Block Device | A 2 GB compressed swap in memory — critical on a Pi with limited RAM to avoid OOM kills under load. |
| OOM | Out of Memory | Condition where the kernel kills processes because RAM is exhausted; zram swap helps prevent this on the Pi 4. |
| aarch64 | 64-bit ARM Architecture | The CPU instruction set of the Raspberry Pi 4; all packages and binaries must be compiled for this architecture. |
| TLA (in context) | Three-Letter Acronym | This section's purpose — defining shorthand terms so the homelab documentation stays accessible. |
| Drift | Configuration Drift | The difference between declared intent (defined) and actual running state (detected); zero drift means the node matches its IaC perfectly. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:43 AM EST.*
