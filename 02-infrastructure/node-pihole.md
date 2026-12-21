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
- **[dnsmasq](/glossary#dnsmasq) drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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

This allows drop-in `.conf` files in `/etc/dnsmasq.d/` to extend Pi-hole's dnsmasq behaviour.

### dnsmasq Drop-in Files

Two custom drop-ins are deployed by the [Ansible](/glossary#ansible) playbook:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi devices
- Provides a "Raspberry Pi Boot" PXE prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (tunnel to `ai-master`) | active |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key task sequence:

1. **Install packages** — [apt](/glossary#apt) with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies `.conf` files to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master.home`, using user `maynard`. This provides the homelab with access to the AI orchestration interface without exposing it directly on the network.

### Drift Monitoring

The `profile_infra.yaml` tracks three states:

- **Defined:** operator-authored intent (roles, services, ports)
- **Detected:** machine-observed reality (running services)
- **Future:** planned work (currently empty for pihole)

All three align — no drift detected.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **FTL** | Fast Traffic Layer — the core engine of Pi-hole that handles DNS filtering and query resolution. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **UEFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; supports larger drives and faster boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC hardware initialization. |
| **autossh** | A program that launches SSH connections and automatically restarts them if they drop — ideal for persistent tunnels. |
| **Caddy** | A web server that acts as a reverse proxy, automatically handling TLS certificates and HTTP routing. |
| **drift** | The difference between declared configuration (defined) and actual running state (detected); zero drift means everything matches intent. |
| **sinkhole** | In networking, a sinkhole redirects unwanted traffic (ads, trackers) to a dead end, effectively blocking it. |
| **MAC prefix** | The first half of a MAC address assigned to a specific manufacturer — used here to identify Raspberry Pi devices. |
| **systemd unit** | A service definition file managed by systemd (Linux's init system) that controls how daemons start, stop, and restart. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:03 PM EST.*
