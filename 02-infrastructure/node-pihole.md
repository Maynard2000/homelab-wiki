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
- **[dnsmasq](/glossary#dnsmasq) [drop-in](/glossary#drop-in) configs** extend [Pi-hole](/glossary#pi-hole)'s built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86-64 (`option:client-arch,7`/`9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`.

**Key variables:**

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

**Task sequence:**

1. **Install packages** — `apt` installs autossh, docker.io, docker-compose, tailscale.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — Ensures `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` exist with correct ownership (`maynard:maynard`, mode `0755`).

### Systemd Units

Both core services run as [systemd](/glossary#systemd) units:

- `pihole-FTL.service` — managed by the Pi-hole installer; listens on port 53.
- `caddy.service` — standard Caddy systemd unit; listens on port 80.

### Network Wiring

- **Port 53 (TCP/UDP):** Primary DNS for all lab clients. Upstream forwards to Cloudflare.
- **Port 80 (TCP):** Caddy [reverse proxy](/glossary#reverse-proxy); routes HTTP traffic to internal services by hostname.
- **Port 69 (UDP):** TFTP for PXE boot file delivery (enabled via dnsmasq `enable-tftp`).
- **Port 8090:** Autossh tunnel endpoint for Raphael web runner access.

### Drift Monitoring

The `profile_infra.yaml` tracks defined vs. detected state. Current status shows **zero drift** — all defined services are detected and running as expected.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **FTL** | Forked The Light — Pi-hole's core DNS engine (replaces legacy PHP/lighttpd) |
| **PXE** | Preboot Execution Environment — network boot protocol for OS provisioning |
| **TFTP** | Trivial File Transfer Protocol — simple UDP file transfer used for boot files |
| **dnsmasq** | Lightweight DNS/DHCP server; Pi-hole embeds it internally |
| **autossh** | Wrapper around SSH that auto-reconnects dropped tunnels |
| **drift** | Divergence between defined (desired) state and detected (actual) state |
| **sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **reverse proxy** | Server that forwards requests to backend services based on hostname/path |
| **systemd** | Linux init system and service manager; manages daemon lifecycle |
| **MAC prefix** | First half of a MAC address identifying hardware manufacturer |
| **netboot.xyz** | Project providing unified network boot menu for multiple OS installers |
| **EFI** | Extensible Firmware Interface — modern BIOS replacement for UEFI boot |
| **drop-in config** | Additional config file loaded by a service without modifying its main config |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:10 AM EST.*
