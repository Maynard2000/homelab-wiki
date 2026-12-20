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
| `02-pxe.conf` | PXE boot server config |
| `05-raphael-dns.conf` | Explicit Raphael DNS override |

**`02-pxe.conf`** enables TFTP serving from `/opt/infra/pxe` and configures DHCP boot for BIOS and EFI x86_64 clients. It also tags Raspberry Pi MAC address ranges (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) to exclude them from netboot.xyz boot, serving them a dedicated "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** pins `raphael.home` to `192.168.1.2` explicitly.

### Reverse Proxy & Tunnels

Caddy runs on port 80 as a systemd service. The node also maintains an **autossh tunnel** (`raphael-tunnel`) forwarding port 8090 to the Raphael web runner on `ai-master`.

### Directory Structure

The playbook ensures `/opt/infra` with subdirectories for Caddy data, owned by user `maynard`:

- `/opt/infra`
- `/opt/infra/caddy`
- `/opt/infra/caddy/data`

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (systemd) | active |

### Installed Packages

The Ansible playbook (`pihole.yml`) installs:

- `autossh` — persistent SSH tunnel management
- `docker.io` — container runtime
- `docker-compose` — multi-container orchestration
- `tailscale` — mesh VPN for remote access

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** via `apt` with cache refresh.
2. **Enable dnsmasq.d loading** via `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstream DNS** via `pihole-FTL --config dns.upstreams`.
4. **Deploy dnsmasq drop-ins** to `/etc/dnsmasq.d/` with a handler to restart `pihole-FTL` on change.
5. **Ensure directory structure** under `/opt/infra`.

### Node Profile

From `profile_infra.yaml`, the node is registered with all three roles defined and detected — no future roles planned. Both services are defined as enabled and detected as running, confirming zero drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. |
| **FTL** | Fork The Lightning — Pi-hole's core DNS engine, a high-performance DNS server and blocker. |
| **PXE** | Preboot eXecution Environment — a protocol allowing computers to boot from a network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses and network settings to devices on a network. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **Caddy** | A web server often used as a reverse proxy — routes incoming HTTP requests to the correct backend service. |
| **autossh** | A program that starts a dedicated SSH connection and monitors it, restarting if it fails — used here for persistent tunnels. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to machines. |
| **Tailscale** | A mesh VPN service that creates private, encrypted networks between devices without complex configuration. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; the firmware interface on most current PCs. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface on older PCs. |
| **Drift** | A mismatch between the defined (desired) state and the detected (actual) state of a node. Zero drift means everything matches. |
| **Sinkhole** | In DNS context, a server that redirects unwanted domains (ads, trackers) to a null address, blocking them. |
| **Reverse Proxy** | A server that sits in front of backend services, receiving client requests and forwarding them to the appropriate service. |
| **MAC Address** | Media Access Control address — a unique hardware identifier assigned to network interfaces, used here for PXE client tagging. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:13 PM EST.*
