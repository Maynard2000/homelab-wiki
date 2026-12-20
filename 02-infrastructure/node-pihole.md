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

- Matches BIOS (`client-arch 0`), EFI x86-64 (`client-arch 7, 9`)
- Identifies Raspberry Pi clients by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- Provides a "Raspberry Pi Boot" PXE prompt for Pi hardware

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP/PXE boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (systemd) | → `ai-master` |

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key task flow:

1. **Install packages** — apt with cache refresh (3600s TTL)
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`
6. **Configure autossh tunnel** — persistent SSH tunnel on port 8090 to `ai-master`

### Node Profile (from `profile_infra.yaml`)

```yaml
pihole:
  registered: true
  roles:
    defined: [dns-sinkhole, reverse-proxy, pxe-boot-server]
    detected: [dns-sinkhole, reverse-proxy, pxe-boot-server]
    future: []
  status:
    defined: active
    detected: active
    drift: none
```

All defined roles are detected as running. No drift between intent and reality.

### Network Role

This node is the **DNS authority** for the entire lab. Any new service requiring a `.home` FQDN must be added to the `pihole_hosts` list in `pihole.yml` and the playbook re-run. The PXE subsystem enables bare-metal provisioning of new nodes (including Raspberry Pi hardware) without manual media preparation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine (replaces legacy dnsmasq-only mode) |
| **PXE** | Preboot Execution Environment — network boot protocol allowing machines to load an OS without local storage |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to deliver boot images |
| **UEFI/EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; supports larger drives and secure boot |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC hardware initialization |
| **dnsmasq** | Lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally |
| **drop-in** | A supplemental config file placed in a directory that the main service reads automatically |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops |
| **reverse proxy** | A server that forwards client requests to backend services, often handling TLS termination |
| **sinkhole** | Redirecting blocked domains to a non-routable address (here, Pi-hole blocks ads at DNS level) |
| **drift** | Discrepancy between declared intent (`defined`) and observed reality (`detected`) |
| **FQDN** | Fully Qualified Domain Name — complete domain path like `pihole.home` |
| **MAC prefix** | First half of a MAC address identifying the hardware vendor (used here to detect Pi devices) |
| **netboot.xyz** | A PXE boot menu offering network-installed OS options |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:44 PM EST.*
