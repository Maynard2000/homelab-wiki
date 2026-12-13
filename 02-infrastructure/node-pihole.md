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
- Raspberry Pi clients receive a dedicated "Raspberry Pi Boot" prompt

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

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`). The tunnel user is `maynard`.

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`
6. **Create directory structure** — `/opt/infra/` tree with correct ownership
7. **Download PXE images** — Alpine Linux and netboot.xyz binaries

Secrets are loaded from `../vars/secrets.yml`.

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
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Faster Than Light — Pi-hole's core DNS engine that replaced legacy dnsmasq-only mode |
| **PXE** | Preboot eXecution Environment — protocol allowing machines to boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used during PXE boot to deliver boot images |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware standard on most current PCs |
| **BIOS** | Basic Input/Output System — legacy firmware interface for older hardware |
| **MAC** | Media Access Control — unique hardware address assigned to every network interface |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines |
| **TLS** | Transport Layer Security — encryption protocol that secures HTTPS connections |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected); zero drift means the system matches its spec |
| **Drop-in** | A small config file placed in a directory that the main service reads automatically to extend behavior |
| **Autossh** | Auto-restarting SSH — tool that maintains a persistent SSH tunnel, reconnecting if it drops |
| **Sinkhole** | A DNS server that blocks (black-holes) unwanted domains like ad servers, returning no answer |
| **Reverse Proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend |
| **Systemd Unit** | A service definition file managed by systemd (Linux's init system) to start/stop/enable services |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:09 AM EST.*
