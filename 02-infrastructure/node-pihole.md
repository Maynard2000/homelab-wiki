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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients; RPi devices get a dedicated boot prompt.

**`05-raphael-dns.conf`** — Explicit address override:

- Maps `raphael.home` to `192.168.1.2` at the dnsmasq level (belt-and-suspenders alongside Pi-hole's local DNS).

### Directory Structure

The playbook ensures the following layout under `/opt/infra/`:

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base directory |
| `/opt/infra/caddy` | `maynard` | Caddy root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/caddy/config` | `maynard` | Caddy config |
| `/opt/infra/pxe` | `maynard` | PXE/TFTP boot files |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with JSON array.
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
6. **Create directory structure** — ensures `/opt/infra` tree with correct ownership.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using the `maynard` user for SSH authentication. This provides local access to the AI/RAG interface without exposing it directly on the network.

### Drift Detection

The profile declares `pihole-FTL` and `caddy` as defined services on ports 53 and 80 respectively. Discovery confirms both are running on the expected ports. No drift is present — defined and detected states are fully aligned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telephony Handlers — the core engine of Pi-hole that performs DNS filtering and resolution |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI-based systems to boot |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC booting |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops — ideal for persistent tunnels |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server that Pi-hole uses internally for name resolution |
| **drop-in config** | A small configuration file placed in a directory (like `/etc/dnsmasq.d/`) that extends or overrides a larger service's settings |
| **reverse proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend |
| **Caddy** | A web server known for automatic HTTPS; used here as the homelab's reverse proxy |
| **drift** | A mismatch between what is declared (intent) and what is actually running (reality) |
| **upstream DNS** | The external DNS servers (here, Cloudflare) that a resolver forwards queries to when it can't answer locally |
| **sinkhole** | A DNS technique where blocked domains are routed to a non-responsive address, effectively "swallowing" ad/tracker requests |
| **Tailscale** | A mesh VPN service that creates a private network between devices without manual port forwarding |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:06 AM EST.*
