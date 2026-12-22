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

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two drop-in configs are deployed to `/etc/dnsmasq.d/`:

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE boot server (TFTP, DHCP matching) |
| `05-raphael-dns.conf` | Explicit DNS for `raphael.home` |

**PXE config (`02-pxe.conf`)** enables TFTP from `/opt/infra/pxe` and matches client architectures (BIOS, EFI x86_64) to serve `netboot.xyz.kpxe` or `netboot.xyz.efi`. Raspberry Pi MAC addresses are matched separately for Pi-specific boot handling.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Key paths under `/opt/infra/` (owned by user `maynard`):

- `/opt/infra/caddy/` — Caddy config and data
- `/opt/infra/pxe/` — TFTP root for PXE boot files

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — Pi-hole v6 CLI config
3. **Set upstream DNS** — via `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies config files, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree with correct ownership
6. **Configure autossh tunnels** — persistent tunnel to `ai-master` on port 8090

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, using user `maynard`. This provides access to the AI/RAG interface through the pihole node's network position.

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined, detected, and running. No future roles are planned. Drift: **none**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Faster Than Light — Pi-hole's core DNS engine daemon |
| **PXE** | Preboot Execution Environment — booting machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to network clients |
| **dnsmasq** | Lightweight DNS/DHCP server; Pi-hole embeds it internally |
| **Caddy** | Web server acting as reverse proxy, routing HTTP to services |
| **autossh** | Auto-restarting SSH tunnel tool for persistent port forwarding |
| **FQDN** | Fully Qualified Domain Name — complete domain like `wiki.home` |
| **drift** | Mismatch between defined (intended) and detected (actual) state |
| **sinkhole** | Blocking DNS queries by returning no answer (ad-blocking) |
| **Tailscale** | WireGuard-based mesh VPN for private networking between nodes |
| **EFI** | Extensible Firmware Interface — modern boot firmware replacing BIOS |
| **RAG** | Retrieval-Augmented Generation — AI pattern using document retrieval |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:04 AM EST.*
