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
- **dnsmasq drop-in configs** extend Pi-hole's built-in dnsmasq for PXE boot and custom [DNS](/glossary#dns) records.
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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE boot server (TFTP, DHCP matching) |
| `05-raphael-dns.conf` | Explicit DNS for `raphael.home` |

**PXE configuration** (`02-pxe.conf`) handles:

- **Client architecture matching:** BIOS (arch 0), EFI x86_64 (arch 7, 9)
- **Raspberry Pi detection:** MAC-based matching for known Pi OUIs (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- **TFTP root:** `/opt/infra/pxe`
- **Boot files:** `netboot.xyz.kpxe` (BIOS), `netboot.xyz.efi` (EFI) — Raspberry Pis are excluded from netboot.xyz and get their own boot path

### Reverse Proxy

Caddy runs as a systemd service on port 80, with its configuration and data stored under `/opt/infra/caddy/`.

### SSH Tunnel

An **autossh** tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling local access to the AI interface.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Service Summary

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml`, targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected. Both services are enabled and running. No drift present.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handling — the core engine of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to deliver boot files. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network; here extended with PXE boot tags. |
| **OUI** | Organizationally Unique Identifier — the first 24 bits of a MAC address, identifying the manufacturer (used here to detect Raspberry Pis). |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally, and drop-in configs extend its behavior. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they fail — used here for persistent tunnels. |
| **Tailscale** | A mesh VPN service that creates private, encrypted networks between devices without manual port forwarding. |
| **Drift** | The difference between defined (intended) state and detected (actual) state in the homelab IaC model. Zero drift means the node matches its declared configuration. |
| **Sinkhole** | In DNS context, a server that redirects unwanted domains (ads, trackers) to a null address, effectively blocking them. |
| **Reverse Proxy** | A server that sits in front of backend services, routing incoming HTTP requests to the appropriate service based on the hostname or path. |
| **Netboot.xyz** | A PXE boot menu that lets you install various operating systems over the network from a single boot file. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:41 PM EST.*
