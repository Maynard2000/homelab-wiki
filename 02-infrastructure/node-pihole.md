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
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients
- Raspberry Pi clients get a dedicated boot prompt instead

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2` (the pihole node itself, which proxies via Caddy)

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`), using the `maynard` user account.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

---

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Directory Structure

Created by the playbook under `/opt/infra/`, owned by `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy` | Caddy root |
| `/opt/infra/caddy/data` | Caddy data store |
| `/opt/infra/caddy/config` | Caddy config |
| `/opt/infra/pxe` | TFTP boot root |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks in execution order:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
6. **Create directory structure** — `/opt/infra` tree with correct ownership
7. **Download Alpine Linux** — (truncated in source; likely for PXE boot media)

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering and resolution |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot files |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs in `/etc/dnsmasq.d/` extend its behavior |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **Reverse Proxy** | A server that sits in front of other servers, forwarding client requests to the appropriate backend |
| **Autossh** | A tool that maintains a persistent SSH tunnel, automatically reconnecting if the connection drops |
| **SSH Tunnel** | An encrypted pathway through an SSH connection that forwards a port from one machine to another |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) — zero drift means the system matches its spec |
| **Sinkhole** | In DNS context, a server that blocks or redirects unwanted domains (ads, trackers) rather than resolving them |
| **FQDN** | Fully Qualified Domain Name — the complete domain name including the TLD (e.g., `pihole.home`) |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; UEFI systems use `.efi` boot files |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs |
| **Tailscale** | A mesh VPN service that creates a private network between devices without manual port forwarding |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:34 AM EST.*
