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

This allows drop-in `.conf` files in `/etc/dnsmasq.d/` to extend Pi-hole's dnsmasq behavior.

### dnsmasq Drop-in Files

Two custom drop-in files are deployed by the [Ansible playbook](/glossary#ansible-playbook):

**`02-pxe.conf`** — PXE boot configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`

**Task flow:**

1. Install packages (`apt`)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Deploy dnsmasq drop-in files (notifies `Restart pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Deploy [autossh](/glossary#autossh) tunnel configs

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling local access to the AI/RAG interface.

### Profile Declaration (`profile_infra.yaml`)

The node is registered with:

- **Roles defined & detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future roles:** none
- **[Drift](/glossary#drift):** none — declared state matches observed reality

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **PXE** | Preboot Execution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for boot images |
| **FTL** | Fast Traffic Layer — Pi-hole's core DNS engine |
| **dnsmasq** | Lightweight DNS/DHCP forwarder embedded in Pi-hole |
| **autossh** | Auto-reconnecting SSH tunnel utility |
| **EFI** | Extensible Firmware Interface — modern BIOS replacement |
| **TLD** | Top-Level Domain — e.g., `.home`, `.dev` |
| **RAG** | Retrieval-Augmented Generation — AI pattern using document retrieval |
| **drift** | Mismatch between declared config and observed system state |
| **sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **reverse proxy** | Server that forwards requests to backend services (here, Caddy) |
| **systemd** | Linux init system and service manager |
| **MAC prefix** | First half of a MAC address, used to identify device manufacturers |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:08 AM EST.*
