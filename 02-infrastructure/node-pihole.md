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
- Serves `netboot.xyz.kpxe` to non-RPi BIOS clients and `netboot.xyz.efi` to non-RPi EFI clients.
- Raspberry Pi devices get a separate boot prompt ("Raspberry Pi Boot") via `pxe-service`.

**`05-raphael-dns.conf`** — Explicit address override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Directory Structure

The playbook ensures the following layout under `/opt/infra/`:

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base directory |
| `/opt/infra/caddy` | `maynard` | Caddy root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/caddy/config` | `maynard` | Caddy config |
| `/opt/infra/pxe` | root | PXE boot files |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Autossh Tunnel

A tunnel named `raphael-tunnel` is configured to forward port **8090** to the Raphael web runner on `ai-master`, using the `maynard` user for SSH authentication.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key tasks in order:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with JSON array.
5. **Deploy dnsmasq drop-ins** — copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`.
6. **Create directory structure** — `/opt/infra/` tree with correct ownership.

The playbook references `../vars/secrets.yml` for sensitive variables (tunnel credentials, etc.).

### Drift Detection

The `profile_infra.yaml` tracks three states:

- **Defined:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future:** `[]` (empty — no planned additions)

All three roles match between defined and detected. Service-level detection confirms both `pihole-FTL` (port 53) and `caddy` (port 80) are running. Drift is **none**.

### Node Registration

The node is `registered: true` in the inventory. Hardware specs (model, RAM, OS, init system, Docker availability) are templated from `INVENTORY.pihole.*` variables, resolved at runtime from `~/homelab-iac/inventory.json`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handling — the core daemon of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI-based systems to boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC booting. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface (e.g., `dc:a6:32:...`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses and network settings to devices on a LAN. |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs in `/etc/dnsmasq.d/` extend its behavior. |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service. |
| **autossh** | A program that wraps SSH to automatically reconnect tunnels if they drop. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that fetches relevant documents before generating a response.

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:55 AM EST.*
