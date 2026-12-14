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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients via `dhcp-match`.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.
- Raspberry Pi clients get a dedicated PXE prompt and service tag.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via dnsmasq `address=` directive.

### Directory Structure

The playbook ensures the following layout under `/opt/infra/`:

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base directory |
| `/opt/infra/caddy` | `maynard` | Caddy root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/caddy/config` | `maynard` | Caddy config |
| `/opt/infra/pxe` | `maynard` | TFTP boot root |

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. This is managed via `autossh` to maintain resilience across network interruptions.

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. Key tasks in execution order:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with JSON array.
5. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
6. **Create directory structure** — `/opt/infra/` tree with correct ownership.

Variables are sourced from `../vars/secrets.yml` and inline vars (`pihole_ip`, `ai_master_ip`, `tunnel_user`).

### Drift Monitoring

The `profile_infra.yaml` tracks three states — `defined` (operator intent), `detected` (machine reality), and `future` (planned work). For `pihole`, all three align at `active` with **zero drift**, confirming the node matches its declared specification exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handlers — the core engine of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI systems to load operating systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs (pre-UEFI). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses and network settings to devices on a network. |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card. |
| **FQDN** | Fully Qualified Domain Name — a complete domain name including the top-level domain (e.g., `pihole.home`). |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine. |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops — used for persistent tunnels. |
| **Tunnel** | A network pathway that forwards traffic through an encrypted or intermediate connection. |
| **Drift** | The difference between what is declared (intent) and what is actually running (reality). Zero drift = perfect alignment. |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs extend its behavior. |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct internal service. |
| **Reverse Proxy** | A server that sits in front of other servers, forwarding client requests to the appropriate backend. |
| **Sinkhole** | In DNS context, deliberately blocking or redirecting unwanted domains (ads, trackers) to nowhere. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like DNS, PXE, or SSH

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:53 PM EST.*
