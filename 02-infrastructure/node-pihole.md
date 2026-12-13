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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- Raspberry Pi clients get a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`

### Directory Structure

All infrastructure artifacts live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy binary & config |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddyfile & TLS certs |
| `/opt/infra/pxe/` | TFTP boot files |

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

The node is provisioned via `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

The playbook loads secrets from `../vars/secrets.yml` and performs these operations in order:

1. Install packages (apt)
2. Enable dnsmasq.d loading in Pi-hole v6
3. Set upstream DNS servers
4. Set local DNS host records
5. Deploy dnsmasq drop-in configs (notifies handler to restart `pihole-FTL`)
6. Create `/opt/infra` directory tree
7. Download Alpine Linux (for PXE boot media)

### Drift Detection

The profile declares two services (`pihole-FTL`, `caddy`) and discovery confirms both are running on their expected ports. The `future` list is empty — no planned additions pending. Drift calculation: **none**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering and DHCP |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot files |
| **UEFI/EFI** | Unified Extensible Firmware Interface — the modern replacement for BIOS; allows booting from drives larger than 2 TB |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card |
| **TTL** | Time To Live — in DNS, how long a cached record remains valid before re-querying |
| **TLS** | Transport Layer Security — encrypts network traffic (Caddy manages TLS certificates automatically) |
| **SSH** | Secure Shell — encrypted remote-login protocol used for the autossh tunnel |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means the system matches its spec |
| **sinkhole** | A DNS server that blocks (or "sinks") requests to known ad/tracker domains by returning no answer |
| **reverse proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs extend its behavior |
| **netboot.xyz** | A project providing network-bootable menus for installing various OSes without physical media |
| **systemd unit** | A service definition file that tells Linux how to start, stop, and monitor a program |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:55 PM EST.*
