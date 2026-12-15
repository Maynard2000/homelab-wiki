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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Pi clients get a "Raspberry Pi Boot" prompt instead

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories:

- `/opt/infra/caddy/` — Caddy configuration
- `/opt/infra/caddy/data/` — Caddy data
- `/opt/infra/pxe/` — PXE boot files (TFTP root)

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, allowing local access to the AI/RAG interface through the pihole node.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `tunnel_user` | `maynard` |
| `ai_master_ip` | `ai-master.home` |
| `family_apps_ip` | `family-apps.home` |

### Playbook Task Flow

1. **Install packages** — apt with `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra/` tree owned by `maynard`

### Profile Registration

In `profile_infra.yaml`, the node is `registered: true` with all three roles matching between defined and detected states. No future roles are planned. The node participates in the homelab's state-semantic model where `defined` = operator intent, `detected` = machine reality, and `drift: none` confirms alignment.

### Network Wiring Summary

| Protocol | Port | Direction | Purpose |
|----------|------|-----------|---------|
| DNS | 53 | inbound | Lab-wide resolution |
| HTTP | 80 | inbound | Reverse proxy |
| TFTP | 69 | inbound | PXE boot files |
| SSH | 8090 | outbound | Tunnel to ai-master |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Forked The Lighttpd — Pi-hole's core DNS engine that replaces dnsmasq in v5+ |
| **PXE** | Preboot eXecution Environment — protocol for booting a computer over the network instead of from a local disk |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to download boot images |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware that starts your computer |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting hardware |
| **TLD** | Top-Level Domain — the suffix of a domain name (`.home`, `.dev`) |
| **FQDN** | Fully Qualified Domain Name — a complete domain name like `pihole.home` |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops |
| **RAG** | Retrieval-Augmented Generation — AI technique that fetches relevant documents before generating a response |
| **drift** | The difference between what's configured (defined) and what's actually running (detected) |
| **sinkhole** | A DNS server that blocks (sinks) requests to known ad/tracking domains |
| **reverse proxy** | A server that

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:05 PM EST.*
