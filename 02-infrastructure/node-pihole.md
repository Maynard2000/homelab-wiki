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
- **[dnsmasq](/glossary#dnsmasq) drop-in configs** extend [Pi-hole](/glossary#pi-hole)'s built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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

### dnsmasq Drop-in Files

Pi-hole v6's built-in dnsmasq is extended via drop-in configs in `/etc/dnsmasq.d/`. The playbook enables this with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

Two drop-in files are deployed:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`) and EFI x86-64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them separately.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2` to non-RPi clients.
- Provides a PXE prompt for Raspberry Pi boot.

**`05-raphael-dns.conf`** — Custom DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Under `/opt/infra/`, owned by user `maynard`:

- `/opt/infra/caddy/` — Caddy configuration and data
- `/opt/infra/pxe/` — PXE boot files served via TFTP

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, enabling remote AI interface access through the pihole node.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt installs [autossh](/glossary#autossh), docker, docker-compose, tailscale.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams` set to Cloudflare.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — ensures `/opt/infra/` tree exists with correct ownership.

Secrets are loaded from `../vars/secrets.yml`.

### Profile Registration

In `profile_infra.yaml`, the node is registered with:

- **Roles defined & detected:** `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`
- **Future roles:** none
- **[Drift](/glossary#drift):** none — defined and detected states are fully aligned

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **FTL** | Fast Telemetry Layer — the core DNS engine of Pi-hole that replaces dnsmasq in v5+; handles query blocking and forwarding. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally and supports drop-in config extensions. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI systems for hardware initialization before OS boot. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization; older than UEFI/EFI. |
| **autossh** | A program that launches SSH connections and automatically restarts them if they drop — ideal for persistent tunnels. |
| **Tailscale** | A mesh VPN service that provides secure private networking between devices without manual port forwarding. |
| **Drift** | In this homelab's state model, drift means a mismatch between the operator-defined intent and the machine-detected reality. |
| **Sinkhole** | A DNS technique where known ad/tracker domains are resolved to a non-routable address, effectively blocking them. |
| **Reverse Proxy** | A server that sits in front of other servers, forwarding client requests to the appropriate backend based on rules. |
| **MAC prefix** | The first half of a MAC address (e.g., `dc:a6:32`), identifying the hardware manufacturer — used here to detect Raspberry Pi devices. |
| **netboot.xyz** | A PXE boot menu that lets you install or boot various OSes over the network from a single boot image. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:43 PM EST.*
