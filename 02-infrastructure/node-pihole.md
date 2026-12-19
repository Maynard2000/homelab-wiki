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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot infrastructure:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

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
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, authenticated as user `maynard`.

### Ansible Playbook

The node is provisioned via `pihole.yml`:

- **Host:** `pihole`
- **Become:** `true` (root)
- **Vars file:** `../vars/secrets.yml`
- **Key tasks:**
  1. Install packages (autossh, docker, tailscale)
  2. Enable dnsmasq.d loading in Pi-hole v6
  3. Set upstream DNS servers
  4. Deploy dnsmasq drop-in configs (notifies handler to restart `pihole-FTL`)
  5. Create `/opt/infra` directory structure
  6. Configure autossh tunnel

### Node Profile Summary

| Field | Value |
|-------|-------|
| Registered | `true` |
| Roles (defined) | dns-sinkhole, reverse-proxy, pxe-boot-server |
| Roles (detected) | dns-sinkhole, reverse-proxy, pxe-boot-server |
| Drift | none |
| Loaded models | none |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Forked The Lighttpd — Pi-hole's core DNS engine (a single binary handling DNS, DHCP, and blocking) |
| **PXE** | Preboot Execution Environment — booting a machine over the network instead of from local disk |
| **TFTP** | Trivial File Transfer Protocol — a minimal file-transfer protocol used by PXE clients to download boot images |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole embeds internally; drop-in configs in `/etc/dnsmasq.d` extend its behavior |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops — used here to maintain a persistent port forward |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI x86_64 refers to 64-bit UEFI boot |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC booting |
| **MAC** | Media Access Control — a unique hardware address assigned to network interfaces, used here to identify Raspberry Pi devices |
| **drift** | The difference between what's *defined* (intended) and what's *detected* (actually running); "none" means perfect alignment |
| **sinkhole** | A DNS technique where blocked domains resolve to nothing (or a dead address), preventing ads/trackers from loading |
| **reverse proxy** | A server that sits in front of other services, receiving client requests and forwarding them to the appropriate backend |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:28 PM EST.*
