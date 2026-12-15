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
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant. Additional entries include `telemetry.maynard-homelab.dev` and `kanban-dev.home`.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients from `192.168.1.2`.
- Raspberry Pi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories:

- `/opt/infra/caddy/` — Caddy configuration and data
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/pxe/` — TFTP root for PXE boot files

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and defines all configuration as variables for idempotent re-runs.

Key task flow:

1. **Install packages** — apt with cache refresh (3600s TTL).
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra/` tree with correct ownership.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. This allows Caddy on `pihole` to proxy requests to the AI interface running on a separate node.

### Network Wiring

- **DNS:** All lab clients point to `192.168.1.2:53` as their resolver. Pi-hole forwards uncached queries to Cloudflare.
- **HTTP:** Caddy listens on port 80, routing requests to internal services by hostname (SNI/Host header matching).
- **PXE/TFTP:** Port 69 (TFTP) serves boot files from `/opt/infra/pxe/` to any bare-metal client requesting network boot.
- **SSH tunnel:** Port 8090 tunneled to `ai-master` for Raphael access.

### Drift Monitoring

The `profile_infra.yaml` tracks three states — `defined` (operator intent), `detected` (observed reality), and `future` (planned). For `pihole`, all three align at `active` with **zero drift**, confirming the node matches its declared configuration exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot Execution Environment — boots machines over network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer for boot |
| **EFI** | Extensible Firmware Interface — modern BIOS replacement |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware network address |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **VPN** | Virtual Private Network — encrypted tunnel between networks |
| **TTL** | Time To Live — cache duration or validity period |
| **SNI** | Server Name Indication — TLS extension revealing target hostname |
| **IaC** | Infrastructure as Code — managing servers via declarative files |
| **Drift** | Difference between declared config and actual running state |
| **Sinkhole** | Deliberately blocking DNS resolution (e.g., ads/tracking) |
| **Drop-in** | Additional config file loaded by a service at startup |
| **Mesh VPN** | Peer-to-peer VPN where all nodes connect directly |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:43 PM EST.*
