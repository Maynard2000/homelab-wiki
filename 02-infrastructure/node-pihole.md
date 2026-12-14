# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node (`192.168.1.2`) is the homelab's network infrastructure gateway, handling three critical roles:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a native service host with Docker available for auxiliary workloads. It acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

Architecture is straightforward:

- **Pi-hole FTL** handles DNS on port 53.
- **Caddy** handles HTTP on port 80.
- **dnsmasq drop-in configs** extend Pi-hole's built-in dnsmasq for PXE boot and custom DNS records.
- An **autossh tunnel** provides access to the Raphael web runner on `ai-master` via port 8090.

**Status:** `active` — defined, detected, and future states all align. Drift: **none**.

## 2. Configuration & Components

### DNS Configuration

Pi-hole v6 is configured via CLI (`pihole-FTL --config`) rather than legacy config files:

- **Upstream DNS:** `1.1.1.1`, `1.0.0.1`
- **Local DNS hosts** (all resolve to `192.168.1.2`):

| FQDN | Purpose |
|------|---------|
| `pihole.home` | This node |
| `jellyfin.home` | Media server |
| `immich.home` | Photo management |
| `raphael.home` | AI/RAG interface |
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients via `dhcp-match`.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- RPi clients get a dedicated "Raspberry Pi Boot" prompt.

**`05-raphael-dns.conf`** — Explicit address override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy config & data |
| `/opt/infra/caddy/data` | Caddy runtime data |
| `/opt/infra/caddy/config` | Caddy configuration |
| `/opt/infra/pxe` | PXE boot files (TFTP root) |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled, running |
| `caddy` | 80 | `caddy.service` | enabled, running |

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — apt with cache refresh (3600s TTL).
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with JSON array.
5. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
6. **Create directory structure** — `/opt/infra/` tree owned by `maynard`.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using SSH user `maynard`. This provides local access to the AI/RAG interface without exposing it directly.

### Drift Detection

The profile confirms zero drift: all defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are detected as running, and both services (`pihole-FTL`, `caddy`) are confirmed active on their expected ports.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot Execution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to network clients |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware address of a network interface |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **RAG** | Retrieval-Augmented Generation — AI technique using document retrieval |
| **TLA** | Three-Letter Acronym |
| **Drift** | Mismatch between declared intent and observed reality |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **Reverse Proxy** | Server that forwards requests to backend services |
| **Autossh** | Auto-restarting SSH tunnel wrapper for persistent port forwarding |
| **Tailscale** | WireGuard-based mesh VPN for private networking |
| **dnsmasq** | Lightweight DNS/DHCP server embedded within Pi-hole |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:02 AM EST.*
