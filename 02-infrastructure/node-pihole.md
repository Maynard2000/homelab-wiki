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

### Static DHCP Reservations

Pi-hole's built-in [DHCP](/glossary#dhcp) server assigns fixed IPs via MAC-to-IP bindings:

| Hostname | IP | MAC |
|----------|-----|-----|
| `pihole` | `192.168.1.2` | `dc:a6:32:4d:53:a4` |
| `ai-master` | `192.168.1.20` | `e8:6a:64:e8:3f:5b` |
| `appliance` | `192.168.1.21` | `d8:3a:dd:6e:b7:a7` |
| `sandbox` | `192.168.1.22` | `e4:5f:01:9c:47:6f` |
| `alpine-mba` | `192.168.1.23` | `00:e0:5c:0a:4a:04` |
| `infra-pi-01` | `192.168.1.10` | `d8:3a:dd:6e:08:3b` |
| `z170n` | `192.168.1.40` | `1c:1b:0d:06:62:2b` |
| `orin-nano` | `192.168.1.41` | `48:b0:2d:f7:a3:e6` |
| `agx-orin` | `192.168.1.42` | `48:b0:2d:78:aa:6a` |
| `worker-01` | `192.168.1.70` | `dc:a6:32:4e:56:be` |

### dnsmasq Drop-in Configs

Pi-hole v6's dnsmasq integration is enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`, which loads files from `/etc/dnsmasq.d/`. Two drop-ins are deployed:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86-64 (`client-arch 7,9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and excludes them from x86 netboot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) from `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2` — ensures Raphael resolves to this node regardless of Pi-hole's regex/blocklist processing.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, authenticated as user `maynard`. This gives local-network access to the AI interface without exposing it directly.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |
| `autossh` | 8090 | (tunnel) | running |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable dnsmasq.d loading:** `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure DHCP reservations:** `pihole-FTL --config dhcp.hosts '<JSON>'` — triggers handler to restart `pihole-FTL`.
4. **Configure upstream DNS:** `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
5. **Deploy dnsmasq drop-ins** to `/etc/dnsmasq.d/`.
6. **Set up [autossh](/glossary#autossh) tunnel** for [Raphael](/glossary#raphael) access.

### Profile Declaration (`profile_infra.yaml`)

The node is registered with:

- **Roles:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` (defined = detected, no drift).
- **Services:** `pihole-FTL` (port 53) and `caddy` (port 80), both enabled and running.
- **Status:** `active` across all dimensions. No future services planned.

### Hardware

The node runs on a Raspberry Pi (MAC prefix `dc:a6:32`), with hardware model and RAM specified via inventory variables. Docker is available for containerized workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name

---
*Curated by Raphael from Git + RAG on 2026-12-25 08:39 PM EST.*
