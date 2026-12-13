# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node is the homelab's **network infrastructure gateway**, serving three defined roles with zero drift between intent and reality:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a **native service host** (not containerized for core services), with Docker available for auxiliary workloads. It sits at `192.168.1.2` and acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

Architecture is straightforward: Pi-hole FTL handles DNS on port 53, Caddy handles HTTP on port 80, and dnsmasq drop-in configs extend Pi-hole's built-in dnsmasq for PXE boot and custom DNS records. An autossh tunnel provides access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090.

**Status:** `active` — defined, detected, and future states all align. Drift: **none**.

---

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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:
- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Raspberry Pi clients get a dedicated "Raspberry Pi Boot" PXE prompt

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy binary & configs |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddyfile & TLS certs |
| `/opt/infra/pxe/` | PXE boot images & TFTP root |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

---

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`). The tunnel authenticates as user `maynard`.

### Ansible Playbook

The node is provisioned by `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key tasks in execution order:

1. **Install packages** — apt with 3600s cache TTL
2. **Enable dnsmasq.d** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstreams** — `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`
6. **Create directory structure** — `/opt/infra/` tree with correct ownership
7. **Download Alpine Linux** — base image for PXE provisioning (referenced in playbook)

The playbook loads secrets from `../vars/secrets.yml` and uses variables for all IP addresses (`pihole_ip`, `family_apps_ip`, `ai_master_ip`) to avoid hardcoding.

### Drift Detection

The profile declares `drift: none` — all three roles (defined) match all three roles (detected), and no future roles are planned. Both services are defined as `enabled` and detected as `running`, confirming full alignment between intent and reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core engine that handles DNS filtering and DHCP |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk |
| **TFTP** | Trivial File Transfer Protocol — lightweight protocol used by PXE to transfer boot files |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining the network |
| **dnsmasq** | Lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs extend its behavior |
| **Caddy** | Web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **Reverse Proxy** | A server that sits in front of other services, forwarding client requests to the right destination |
| **Autossh** | A tool that wraps SSH to create automatically-reconnecting tunnels when connections drop |
| **Tunnel** | An encrypted pathway through SSH that forwards a port from one machine to another |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware that starts a PC |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting computers |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card |
| **Drift** | The gap between declared intent (defined) and observed reality (detected) in the homelab |
| **Sinkhole** | A DNS server that blocks requests to known ad/tracker domains by returning no answer |
| **FQDN** | Fully Qualified Domain Name — a complete domain name like `pihole.home` |
| **Tailscale** | A mesh VPN that creates private networks between devices without manual port forwarding |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:30 AM EST.*
