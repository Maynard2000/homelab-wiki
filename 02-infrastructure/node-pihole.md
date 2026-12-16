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

| FQDN (cont.) | Purpose |
|--------------|---------|
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-In Configs

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- RPi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` and subdirectories (`/opt/infra/caddy`, `/opt/infra/caddy/data`) exist, owned by user `maynard`.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, allowing local access to the AI interface through the pihole node.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml`:

- **Hosts:** `pihole`
- **Privilege escalation:** `become: true`
- **Vars file:** `../vars/secrets.yml`

Key tasks in order:

1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`).
2. Enable Pi-hole v6 dnsmasq.d loading via CLI.
3. Configure upstream DNS servers via CLI.
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`).
5. Create `/opt/infra` directory structure.
6. (Remaining tasks truncated — likely Caddy config, autossh systemd unit, and PXE file deployment.)

### Systemd Units

| Unit | Purpose |
|------|---------|
| `pihole-FTL.service` | Core DNS engine |
| `caddy.service` | Reverse proxy |
| autossh (implied) | Tunnel to `ai-master:8090` |

### Network Wiring

| Item | Detail |
|------|--------|
| DNS (UDP/TCP 53) | Primary resolver for all lab clients |
| HTTP (80) | Caddy reverse proxy |
| SSH tunnel (8090) | Forwarded to Raphael on `ai-master` |
| TFTP (69) | PXE boot file serving |
| DHCP | PXE boot tag assignment via dnsmasq |

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected. No future roles are planned. Drift is **none** — the node matches its declared intent exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Forked The Lighttpd — the core daemon of Pi-hole that handles DNS query processing, blocking, and caching. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network; here extended to tag clients for PXE. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI systems to boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC booting. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface (e.g., `dc:a6:32:...`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops. |
| **Tunnel** | A port-forwarding pathway through an encrypted connection, making a remote service accessible locally. |
| **Reverse Proxy** | A server that sits in front of other servers, routing incoming HTTP requests to the correct backend. |
| **Caddy** | A web server known for automatic HTTPS; here used as the reverse proxy. |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole embeds it internally and extends it with drop-in config files. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); "none" means perfect alignment.

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:32 PM EST.*
