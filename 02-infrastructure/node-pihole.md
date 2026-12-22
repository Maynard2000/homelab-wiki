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

Pi-hole v6's built-in dnsmasq is extended via drop-in configs deployed to `/etc/dnsmasq.d/`. The Ansible playbook enables this with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

Two drop-in files are managed:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7,9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from x86 netboot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) from `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via dnsmasq `address=` directive.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, allowing local access to the AI interface through the pihole node.

### Installed Packages

The playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infrastructure dir |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP/PXE boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (user-level) | active |

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks in execution order:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`.
6. **Deploy Caddy config** — to `/opt/infra/caddy/`.
7. **Set up autossh tunnel** — port 8090 to `ai-master`.

### Drift Detection

The profile declares `drift: none` — all defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) match detected state. No future roles are planned.

### Network Position

The pihole node sits at the network edge as the default DNS and HTTP entry point. All `.home` domains resolve here, and Caddy reverse-proxies to backend services. The PXE capability allows any bare-metal device on the LAN to boot via netboot.xyz without physical media.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot eXecution Environment — booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **UEFI** | Unified Extensible Firmware Interface — modern BIOS replacement |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware network address |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **drift** | Divergence between declared intent and observed reality |
| **dnsmasq** | Lightweight DNS/DHCP forwarder embedded in Pi-hole |
| **autossh** | Auto-restarting SSH tunnel wrapper |
| **sinkhole** | Deliberately blocking DNS queries (e.g., ad domains) |
| **reverse proxy** | Server that forwards requests to backend services |
| **netboot.xyz** | Project providing network-bootable OS installers |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:46 PM EST.*
