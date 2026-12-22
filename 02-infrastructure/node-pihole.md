# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node (`192.168.1.2`) is the homelab's network infrastructure gateway, handling three critical roles:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a native service host with Docker available for auxiliary workloads. It acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

**Architecture at a glance:**

- **Pi-hole FTL** handles DNS on port 53 (systemd unit `pihole-FTL.service`).
- **Caddy** handles HTTP on port 80 (systemd unit `caddy.service`).
- **[dnsmasq](/glossary#dnsmasq) [drop-in](/glossary#drop-in) configs** extend Pi-hole's built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

This allows custom drop-in files in `/etc/dnsmasq.d/` to extend dnsmasq behaviour beyond Pi-hole's core ad-blocking.

### dnsmasq Drop-in Files

Two custom configs are deployed by the `pihole.yml` playbook:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi devices
- Provides a "Raspberry Pi Boot" prompt for Pi hardware

**`05-raphael-dns.conf`** — Explicit DNS override:

```
address=/raphael.home/192.168.1.2
```

### Reverse Proxy & Tunnels

Caddy runs on port 80 as a systemd service. The node also maintains an **autossh tunnel** (`raphael-tunnel`) forwarding port 8090 to the Raphael web runner on `ai-master`, using the `maynard` user account.

### Installed Packages

The playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

## 3. Deployment & Wiring

### Service Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| Raphael tunnel | 8090 | autossh | active |

### Directory Structure

The playbook creates `/opt/infra` with subdirectories owned by `maynard`:

- `/opt/infra/caddy` — Caddy configuration
- `/opt/infra/caddy/data` — Caddy persistent data
- `/opt/infra/pxe` — TFTP root for PXE boot files

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. Install required packages ([autossh](/glossary#autossh), docker, tailscale)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Deploy custom dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Ensure `/opt/infra` directory structure
6. Set up autossh tunnels

### Profile Declaration

In `profile_infra.yaml`, the node is registered with:

- **Roles defined & detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future roles:** none planned
- **[Drift](/glossary#drift):** none — defined and detected states are in full alignment

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **PXE** | Preboot eXecution Environment — boots machines over the network |
| **FTL** | Faster Than Light — Pi-hole's DNS engine (DNS + DHCP + TFTP) |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **VPN** | Virtual Private Network — encrypted tunnel between networks |
| **Tailscale** | Mesh VPN service that creates private networks between devices |
| **Autossh** | Tool that wraps SSH to automatically reconnect dropped tunnels |
| **Caddy** | Web server / reverse proxy with automatic HTTPS |
| **dnsmasq** | Lightweight DNS forwarder and DHCP server (embedded in Pi-hole) |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **Reverse proxy** | Server that forwards requests to backend services based on hostname/path |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `pihole.home`) |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:41 AM EST.*
