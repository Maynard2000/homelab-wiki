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
- **dnsmasq drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](#learning-corner) boot and custom DNS records.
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

### dnsmasq Drop-in Files

Pi-hole v6's built-in dnsmasq is extended via drop-in configs in `/etc/dnsmasq.d/`. The Ansible playbook enables this with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

Two [drop-in](/glossary#drop-in) files are deployed:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`) and UEFI x86-64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from x86 netboot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) from `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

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
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. It runs under the `maynard` user via `autossh` for automatic reconnection.

### Ansible Playbook

The node is provisioned by `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key task flow:

1. **Install packages** — apt with cache refresh.
2. **Enable [dnsmasq](/glossary#dnsmasq).d loading** — [Pi-hole](/glossary#pi-hole) v6 CLI config.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`.
4. **Deploy dnsmasq drop-ins** — copy `.conf` files, notify handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`.
6. **Configure [autossh](/glossary#autossh) tunnel** — systemd service for persistent port forwarding.

Secrets are loaded from `../vars/secrets.yml`.

### Node Profile (profile_infra.yaml)

The `pihole` node is registered with:

- **Roles defined & detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future roles:** none
- **[Drift](/glossary#drift):** none — defined and detected states are fully aligned
- **[Docker](/glossary#docker):** available for auxiliary workloads
- **Init system:** systemd

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering, caching, and query logging. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot images. |
| **UEFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; supports larger drives and faster boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface (e.g., `dc:a6:32:...`). |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to machines. |
| **autossh** | A wrapper around SSH that automatically restarts the connection if it drops — ideal for persistent tunnels. |
| **Tunnel** | A network pathway that forwards traffic through an encrypted connection from one machine to another. |
| **Drift** | A mismatch between the operator's defined intent and the machine's detected reality — indicates config divergence. |
| **Sinkhole** | A DNS server that blocks (or "sinks") requests to known ad/tracker domains, preventing them from resolving. |
| **Reverse Proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend. |
| **netboot.xyz** | A project providing network-bootable images for multiple OS installers and utilities. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:41 PM EST.*
