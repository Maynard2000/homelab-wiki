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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`
- Raspberry Pis get a dedicated "Raspberry Pi Boot" PXE prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The Ansible playbook ensures these are present:

- `autossh` — persistent SSH tunneling
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
├── pxe/
```

Owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. Managed via `autossh` under user `maynard`.

### Ansible Playbook

The node is provisioned by `pihole.yml`:

- **Host:** `pihole`
- **Privilege escalation:** `become: true`
- **Vars file:** `../vars/secrets.yml`
- **Key tasks:**
  1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`)
  2. Enable Pi-hole v6 dnsmasq.d loading
  3. Configure upstream DNS servers
  4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
  5. Create `/opt/infra` directory structure
  6. Set up autossh tunnel configuration

### Node Profile (profile_infra.yaml)

| Field | Value |
|-------|-------|
| Registered | `true` |
| Roles (defined) | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Roles (detected) | All three confirmed |
| Drift | `none` |
| Future roles | None planned |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS query processing, blocking, and logging. |
| **PXE** | Preboot eXecution Environment — a protocol allowing machines to boot from a network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to deliver boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; UEFI systems use `.efi` boot files. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC hardware initialization. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **autossh** | A program that monitors and automatically restarts SSH connections that drop, maintaining persistent tunnels. |
| **Caddy** | A web server that functions as a reverse proxy, handling HTTP routing and TLS termination. |
| **MAC prefix** | The first half of a MAC address (e.g., `dc:a6:32`), identifying the hardware manufacturer — used here to detect Raspberry Pi devices. |
| **Drift** | The difference between defined (intended) state and detected (actual) state in infrastructure-as-code. |
| **Sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, preventing ad/tracker connections. |
| **netboot.xyz** | A PXE boot menu offering network-based OS installation options. |
| **systemd** | The init system and service manager on modern Linux; manages service lifecycle via unit files. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:00 PM EST.*
