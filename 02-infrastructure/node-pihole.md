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

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE boot server configuration |
| `05-raphael-dns.conf` | Explicit Raphael DNS record |

**PXE boot (`02-pxe.conf`)** handles three client architectures:

- **BIOS** (client-arch 0) → `netboot.xyz.kpxe`
- **EFI x86_64** (client-arch 7, 9) → `netboot.xyz.efi`
- **Raspberry Pi** (MAC-based detection) → dedicated boot prompt

TFTP root is set to `/opt/infra/pxe`. Raspberry Pi detection uses MAC address prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Key paths under `/opt/infra/` (owned by user `maynard`):

- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/pxe/` — PXE boot files served via TFTP

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |
| `autossh` | 8090 | (tunnel) | to `ai-master` |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree with correct ownership
6. **Configure autossh tunnel** — port 8090 to `ai-master.home`

Secrets are loaded from `../vars/secrets.yml`.

### Node Profile (profile_infra.yaml)

The node is registered with all three roles matching between `defined` and `detected` states. No future roles are planned. Both services show `enabled` in intent and `running` in detection — zero drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses |
| **FTL** | Forked The Lighttpd — Pi-hole's core DNS engine (formerly just "Pi-hole") |
| **PXE** | Preboot Execution Environment — protocol for booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE for boot images |
| **dnsmasq** | Lightweight DNS/DHCP server that Pi-hole embeds internally |
| **Caddy** | Web server acting as a reverse proxy, routing HTTP requests to backend services |
| **autossh** | Tool that maintains a persistent SSH tunnel, auto-reconnecting on failure |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS in UEFI systems |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `pihole.home`) |
| **drift** | Mismatch between declared intent (`defined`) and observed reality (`detected`) |
| **sinkhole** | DNS technique that blocks unwanted domains by returning a null/blackhole response |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **TLA** | Three-Letter Acronym — shorthand abbreviation for a technology or concept |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:53 PM EST.*
