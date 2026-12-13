# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node is the homelab's **network infrastructure gateway**, serving three defined roles with zero drift between intent and reality:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a **native service host** (not containerized for core services), with Docker available for auxiliary workloads. It sits at `192.168.1.2` and acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

Architecture is straightforward: Pi-hole FTL handles DNS on port 53, Caddy handles HTTP on port 80, and dnsmasq drop-in configs extend Pi-hole's built-in dnsmasq for PXE boot and custom DNS records. An autossh tunnel provides access to the Raphael web runner on `ai-master`.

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
- Identifies Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients
- Provides a "Raspberry Pi Boot" PXE prompt

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy binary & config |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddyfile & TLS certs |
| `/opt/infra/pxe/` | TFTP root for PXE boot |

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

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`.

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. Install packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`)
2. Enable Pi-hole v6 dnsmasq.d loading via CLI
3. Set upstream DNS servers via `pihole-FTL --config dns.upstreams`
4. Set local DNS hosts via `pihole-FTL --config dns.hosts`
5. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
6. Create `/opt/infra` directory structure
7. Download Alpine Linux (for PXE boot media)

### Key IP References

| Host | IP | Role in wiring |
|------|----|----------------|
| `pihole` | `192.168.1.2` | DNS, proxy, PXE |
| `family_apps` | `192.168.1.10` | App target |
| `ai-master` | `192.168.1.102` | Tunnel endpoint |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Faster Than Light — Pi-hole's core DNS engine, replacing the older dnsmasq-only approach in v6 |
| **PXE** | Preboot eXecution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot files |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining the network |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI-booting machines |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs |
| **MAC** | Media Access Control — a unique hardware identifier burned into a network interface card |
| **SSH** | Secure Shell — encrypted remote-login protocol used for tunneling and administration |
| **Autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops |
| **Tunnel** | A persistent network pathway that forwards a port from one machine to another through an encrypted connection |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state) on a node |
| **Sinkhole** | A DNS server that blocks requests to known ad/tracker domains, returning no answer |
| **Reverse Proxy** | A server that sits in front of other services, routing incoming HTTP requests to the correct backend |
| **Caddy** | A web server known for automatic HTTPS; here used as the homelab's reverse proxy |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like DNS, PXE, etc. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:56 PM EST.*
