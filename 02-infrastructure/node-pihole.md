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
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi devices

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
├── pxe/
```

Owned by user `maynard`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling local access to the AI/RAG interface.

## 3. Deployment & Wiring

### Service Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| Autossh tunnel | 8090 | (systemd user) | active |

### Ansible Playbook

The node is provisioned via `pihole.yml`:

- **Target:** `hosts: pihole`, `become: true`
- **Vars file:** `../vars/secrets.yml`
- **Key tasks:**
  1. Install packages (`apt`)
  2. Enable dnsmasq.d loading (`pihole-FTL --config`)
  3. Set upstream DNS servers
  4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
  5. Create `/opt/infra` directory structure
  6. Configure autossh tunnel

### Profile Registration

From `profile_infra.yaml`:

- **Registered:** `true`
- **Roles defined & detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future roles:** none
- **Drift:** `none` — all defined services are running as expected

### Network Position

The `pihole` node sits at the network edge as the default DNS resolver. All `.home` domain lookups across the lab resolve through this node, which then forwards unblocked queries upstream to Cloudflare. Caddy fronts HTTP traffic on port 80, routing requests to internal services based on hostname.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Transmission Layer — the core daemon of Pi-hole that handles DNS filtering and query resolution. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from a network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot images. |
| **UEFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS, used for system boot on contemporary hardware. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization at boot time. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they fail — used here for persistent tunnels. |
| **drift** | In this homelab's state model, drift indicates a mismatch between defined (intended) state and detected (actual) state. |
| **sinkhole** | A DNS technique where queries for known ad/tracker domains are blocked (returned as NXDOMAIN or 0.0.0.0). |
| **reverse proxy** | A server that sits in front of backend services, routing incoming HTTP requests to the appropriate service based on hostname or path. |
| **MAC prefix** | The first half of a MAC address, used to identify hardware manufacturers — here used to detect Raspberry Pi devices for PXE differentiation. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:26 PM EST.*
