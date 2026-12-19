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

### dnsmasq Drop-in Configs

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (arch 0), EFI x86_64 (arch 7/9) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
└── pxe/
```

All owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. Install required packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`).
2. Enable Pi-hole v6 dnsmasq.d loading via CLI.
3. Configure upstream DNS servers.
4. Deploy custom dnsmasq drop-in files (notifies handler to restart `pihole-FTL`).
5. Ensure `/opt/infra` directory structure exists.

Variables are sourced from `../vars/secrets.yml` and inline playbook vars.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master.home`, enabling local access to the AI interface.

### Drift Status

| State | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | none |

No configuration drift detected. All defined roles and services match observed reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **FTL** | Fast Traffic Layer — Pi-hole's core DNS engine that replaces dnsmasq in v5+. |
| **PXE** | Preboot Execution Environment — protocol allowing machines to boot from the network without a local OS. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to load boot images. |
| **UEFI/EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; supports larger drives and faster boot. |
| **dnsmasq** | Lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **drop-in config** | A small config file placed in a directory that the main service reads automatically. |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops. |
| **reverse proxy** | A server that forwards client requests to backend services, often handling TLS termination. |
| **Caddy** | A web server known for automatic HTTPS; used here as a lightweight reverse proxy. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). |
| **sinkhole** | A DNS server that blocks (null-routes) requests to known ad/tracking domains. |
| **MAC prefix** | The first half of a MAC address identifying the hardware manufacturer/vendor. |
| **netboot.xyz** | A PXE boot menu offering network-based OS installation for various distributions. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:12 PM EST.*
