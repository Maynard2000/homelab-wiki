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

### dnsmasq Drop-in Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi clients by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`
- Raspberry Pis are excluded from netboot.xyz and get their own boot prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The Ansible playbook (`pihole.yml`) installs:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN for remote access

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy configuration and data, owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (systemd) | Raphael web runner |

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, allowing local access to the AI interface without exposing it directly on the network.

### Drift Monitoring

The node's status is tracked across three dimensions:

- **Defined:** operator-authored intent (`active`)
- **Detected:** machine-observed reality (`active`)
- **Future:** planned work (none)

Current drift: **none** — all defined services are detected running.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fork The Lightning — the core DNS engine of Pi-hole that replaces dnsmasq internally. |
| **PXE** | Preboot eXecution Environment — a protocol allowing computers to boot from a network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot images. |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole embeds it internally, and drop-in configs extend its behavior. |
| **autossh** | A program that monitors and automatically restarts SSH tunnels if they drop. |
| **Caddy** | A web server acting as a reverse proxy, routing HTTP requests to appropriate backend services. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI x86_64 refers to 64-bit UEFI boot. |
| **MAC** | Media Access Control — a unique hardware identifier assigned to network interfaces, used here to identify Pi devices. |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node. |
| **Sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, preventing ad/malware connections. |
| **Mesh VPN** | A peer-to-peer network (like Tailscale) where each node connects directly to others without a central server. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:59 PM EST.*
