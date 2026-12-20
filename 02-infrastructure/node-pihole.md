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
| `05-raphael-dns.conf` | Explicit Raphael DNS record |

**`02-pxe.conf`** enables TFTP serving from `/opt/infra/pxe` and configures DHCP boot for:

- **BIOS clients** (option 0): boots `netboot.xyz.kpxe`
- **EFI x86_64 clients** (options 7, 9): boots `netboot.xyz.efi`
- **Raspberry Pi clients** (MAC-based detection): separate PXE prompt

Raspberry Pi MAC prefixes recognized: `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`.

**`05-raphael-dns.conf`** pins `raphael.home` to `192.168.1.2` explicitly.

### Reverse Proxy & Tunnels

Caddy runs as a systemd service on port 80, serving as the lab's HTTP reverse proxy. Configuration lives under `/opt/infra/caddy/`.

An **autossh tunnel** named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, managed under user `maynard`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Service Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| Raphael tunnel | 8090 | autossh | active |

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
├── pxe/          ← TFTP root for PXE boot
```

All owned by user `maynard`.

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. Install packages (autossh, docker, tailscale)
2. Enable `/etc/dnsmasq.d` loading in Pi-hole v6
3. Configure upstream DNS servers
4. Deploy dnsmasq drop-in files (notifies restart of `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Set up autossh tunnels

### Drift Monitoring

The node's status is tracked across three dimensions:

- **Defined** (operator intent): `active`
- **Detected** (machine reality): `active`
- **Future** (planned): `active`
- **Drift**: **none** — all states align

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot eXecution Environment — boots machines over network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to network clients |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **autossh** | Auto-restarting SSH — maintains persistent tunnels |
| **TTL** | Time To Live — how long DNS records are cached |
| **FQDN** | Fully Qualified Domain Name — complete domain (e.g., `pihole.home`) |
| **drift** | Mismatch between defined intent and detected reality |
| **sinkhole** | A DNS server that blocks (blackholes) unwanted domains |
| **reverse proxy** | Server that forwards HTTP requests to backend services |
| **drop-in config** | Additional config file loaded by a service at startup |
| **systemd** | Linux init system that manages services and their lifecycle |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:21 AM EST.*
