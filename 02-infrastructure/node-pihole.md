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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
- Pi clients receive a "Raspberry Pi Boot" prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infrastructure dir |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data storage |
| `/opt/infra/pxe` | — | PXE boot file root |

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and defines all configuration as playbook variables (`pihole_upstreams`, `pihole_hosts`, `dnsmasq_configs`, `autossh_tunnels`).

Key deployment tasks:

1. **Package install** — apt with cache refresh.
2. **Pi-hole v6 config** — CLI-based upstream and dnsmasq.d toggle.
3. **dnsmasq drop-ins** — templated copy with `notify: Restart pihole-FTL`.
4. **Directory scaffolding** — `/opt/infra` tree owned by `maynard`.
5. **Autossh tunnel** — persistent tunnel to `ai-master` on port 8090 for Raphael web runner access.

### Network Wiring

- **DNS:** All lab clients point to `192.168.1.2:53` as their resolver.
- **HTTP:** Caddy listens on port 80, reverse-proxying to internal services.
- **PXE/TFTP:** Port 69 (TFTP) serves boot files from `/opt/infra/pxe`.
- **Tunnel:** Autossh maintains a reverse tunnel exposing Raphael's web runner on port 8090.

### Drift Monitoring

The `profile_infra.yaml` tracks defined vs. detected state. For `pihole`, all three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected. Both services (`pihole-FTL`, `caddy`) are defined as enabled and detected as running. Drift is **none**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Faster Than Light — the core engine of Pi-hole that handles DNS query processing, blocking, and logging. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to download boot images. |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally to resolve local hostnames and assign IPs. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; the firmware standard on most current PCs. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs, predating EFI. |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to machines. |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops — ideal for persistent tunnels. |
| **reverse proxy** | A server that sits in front of other services, receiving requests and forwarding them to the correct backend. |
| **Caddy** | A web server known for automatic HTTPS; here used as the lab's reverse proxy. |
| **drift** | The difference between what's *defined* (intended config) and what's *detected* (actual running state). |
| **sinkhole** | A DNS server that blocks requests to known ad/tracker domains by returning no answer. |
| **drop-in config** | A small config file placed in a directory (like `/etc/dnsmas

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:43 AM EST.*
