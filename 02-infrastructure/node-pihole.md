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

### dnsmasq Drop-in Files

Two custom drop-ins are deployed by the [Ansible](/glossary#ansible) playbook:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
└── pxe/
```

Owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`.

**Key tasks in order:**

1. Install required packages (`apt`)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Deploy custom dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
5. Ensure `/opt/infra` directory structure exists

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. This allows local access to the AI/RAG interface without exposing it directly.

### Network Wiring

- **DNS:** All lab clients point to `192.168.1.2:53` for name resolution.
- **HTTP:** Caddy listens on `:80` for reverse-proxy routing to internal services.
- **TFTP:** PXE boot traffic served from `/opt/infra/pxe` on port 69 (via dnsmasq's `enable-tftp`).
- **Tailscale:** Installed for mesh VPN connectivity.

### Drift Monitoring

The `profile_infra.yaml` tracks three states:

- **Defined:** Operator-authored intent (roles, services)
- **Detected:** Machine-observed reality (refreshed by discovery)
- **Future:** Planned work (excluded from drift calculations)

Current drift: **none** — all defined services are detected and running.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from a network rather than a local disk. |
| **FTL** | Fast Telemetry Layer — the core DNS engine inside Pi-hole that handles query filtering and forwarding. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE clients to download boot images. |
| **UEFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; supports larger drives and faster boot. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization during boot. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — ideal for persistent tunnels. |
| **drift** | The difference between declared configuration (defined) and actual running state (detected). Zero drift means the system matches its intended state. |
| **sinkhole** | A DNS technique where blocked domains return a non-routable address, preventing ad/malware connections. |
| **reverse proxy** | A server that forwards client requests to appropriate backend services, abstracting internal topology. |
| **MAC prefix** | The first half of a MAC address, identifying the hardware manufacturer — used here to detect Raspberry Pi devices. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:46 AM EST.*
