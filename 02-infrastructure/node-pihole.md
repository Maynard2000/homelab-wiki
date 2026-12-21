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

This allows drop-in `.conf` files in `/etc/dnsmasq.d/` to extend dnsmasq behavior without modifying Pi-hole's core configuration.

### dnsmasq Drop-in Configs

Two custom drop-in files are deployed by the [Ansible playbook](/glossary#ansible-playbook):

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot.xyz.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy configuration and data, owned by user `maynard`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copies `.conf` files to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Ensure directory structure** — creates `/opt/infra` tree owned by `maynard`.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, using user `maynard` and managed via `autossh` for connection resilience.

### Profile Registration

In `profile_infra.yaml`, the node is registered with roles `dns-sinkhole`, `reverse-proxy`, and `pxe-boot-server`. No future roles are planned. Both defined and detected services match with zero drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **dnsmasq** | Lightweight DNS/DHCP forwarder embedded in Pi-hole |
| **PXE** | Preboot eXecution Environment — network boot protocol |
| **TFTP** | Trivial File Transfer Protocol — simple file serving for boot |
| **EFI** | Extensible Firmware Interface — modern BIOS replacement |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **Caddy** | Web server acting as reverse proxy |
| **autossh** | Auto-restarting SSH tunnel utility |
| **FQDN** | Fully Qualified Domain Name — complete domain path |
| **drift** | Mismatch between defined intent and detected reality |
| **sinkhole** | DNS technique blocking unwanted domains by returning no answer |
| **MAC** | Media Access Control — hardware network address |
| **apt** | Advanced Package Tool — Debian package manager |

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:25 PM EST.*
