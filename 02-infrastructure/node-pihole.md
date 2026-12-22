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

This allows drop-in `.conf` files in `/etc/dnsmasq.d/` to extend Pi-hole's built-in dnsmasq behavior.

### dnsmasq Drop-in Configs

Two custom drop-in files are deployed by the `pihole.yml` playbook:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
- Pi clients receive a "Raspberry Pi Boot" prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/`.

### Installed Packages

The playbook ensures these packages are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` + `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories for Caddy configuration (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE boot files (`/opt/infra/pxe`).

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master.home`. This is managed by `autossh` under user `maynard`.

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and performs:

1. **Package install** — apt installs [autossh](/glossary#autossh), docker.io, docker-compose, tailscale.
2. **Pi-hole v6 config** — enables `/etc/dnsmasq.d` loading and sets upstream DNS via `pihole-FTL --config`.
3. **dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
4. **Directory scaffolding** — ensures `/opt/infra/` tree exists with correct ownership.
5. **Tunnel setup** — configures the autossh tunnel to `ai-master` on port 8090.

Key variables from the playbook:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |
| `pihole_upstreams` | `1.1.1.1`, `1.0.0.1` |

### Drift Monitoring

Per `profile_infra.yaml`, the node's status is tracked across three dimensions:

- **Defined:** `active` (operator intent)
- **Detected:** `active` (machine-observed)
- **Future:** `active` (planned)
- **Drift:** `none`

No future roles or services are planned. The node is fully converged.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering, query logging, and DHCP. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; supports larger boot partitions and UEFI boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC hardware initialization. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — ideal for persistent tunnels. |
| **Caddy** | A web server with automatic HTTPS; here used as a reverse proxy to route HTTP traffic to internal services. |
| **MAC prefix** | The first half of a MAC address (e.g., `dc:a6:32`), identifying the hardware manufacturer — used here to detect Raspberry Pi devices. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) — zero drift means the system matches its configuration. |
| **Sinkhole** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:05 AM EST.*
