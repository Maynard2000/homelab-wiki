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
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) from `192.168.1.2`
- Raspberry Pis are excluded from netboot.xyz (`tag:!rpi`) and get a dedicated PXE prompt

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The Ansible playbook ensures these packages are present:

- `autossh` — persistent SSH tunneling
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

The playbook creates `/opt/infra` with subdirectories for Caddy configuration and data, owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (systemd) | → `ai-master` |

### Ansible Playbook

The node is provisioned via `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key task flow:

1. **Install packages** — apt with `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`
6. **Configure autossh tunnel** — persistent tunnel on port 8090 to `ai-master` for Raphael web runner access

### Node Profile Summary

| Attribute | Value |
|-----------|-------|
| Registered | `true` |
| Roles (defined) | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Roles (detected) | All three confirmed |
| Drift | **none** |
| Future roles | None planned |

The node is fully operational with zero drift between defined intent and detected reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS resolution, query logging, and ad blocking. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot images. |
| **UEFI / EFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; supports larger drives and faster boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for hardware initialization before OS boot. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally to handle DNS queries. |
| **drop-in config** | A small configuration file placed in a directory (e.g., `/etc/dnsmasq.d/`) that extends or overrides a larger service's settings. |
| **autossh** | A program that monitors and automatically restarts SSH connections if they drop, used here for persistent tunnels. |
| **reverse proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend based on hostname or path. |
| **Caddy** | A web server known for automatic HTTPS; here used as the homelab's reverse proxy on port 80. |
| **systemd** | The init system and service manager on modern Linux; manages startup, shutdown, and lifecycle of services via unit files. |
| **drift** | The difference between what is defined (intended state) and what is detected (actual state). Zero drift means perfect alignment. |
| **Tailscale** | A mesh VPN service that creates a private network between devices using WireGuard, enabling secure remote access. |
| **MAC prefix** | The first half of a MAC address (e.g., `dc

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:35 AM EST.*
