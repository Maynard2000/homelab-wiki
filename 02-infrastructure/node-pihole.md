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
- Serves `netboot.xyz.kpxe` to BIOS clients and `netboot.xyz.efi` to EFI clients, excluding Raspberry Pis (which get their own boot path).

**`05-raphael-dns.conf`** — Explicit address mapping:

- `address=/raphael.home/192.168.1.2` — ensures Raphael resolves locally regardless of Pi-hole's internal cache state.

### Directory Structure

All infrastructure artifacts live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy binary and config |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddyfile and TLS certs |
| `/opt/infra/pxe/` | TFTP root for PXE boot files |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned by `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'` with all `.home` entries.
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
6. **Create directory structure** — ensures `/opt/infra/` tree exists with correct ownership.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. This allows local access to the AI interface without exposing it directly on the network.

### Node Profile Summary

| Attribute | Value |
|-----------|-------|
| Registered | `true` |
| Roles (defined) | `dns-sinkhole`, `reverse-proxy`, `pxe-boot-server` |
| Roles (detected) | All three confirmed |
| Drift | None |
| Future roles | None planned |

The node is fully converged — no pending changes, no unplanned services, no drift between declared intent and observed reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Fast Telephony Handling — the core engine of Pi-hole that performs DNS filtering and resolution. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI systems to boot. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC boot (client-arch 0). |
| **MAC** | Media Access Control — a unique hardware address assigned to every network interface. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses and network settings to devices. |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole embeds internally to handle DNS queries. |
| **Reverse Proxy** | A server that sits in front of other servers, forwarding client requests to the appropriate backend. |
| **Autossh** | A tool that wraps SSH to create automatically-reconnecting tunnels when connections drop. |
| **Drift** | The difference between what's declared in config (intent) and what's actually running (reality). |
| **FQDN** | Fully Qualified Domain Name — a complete domain name like `pihole.home` (not a short hostname). |
| **Sinkhole** | In DNS context, "blocking" a domain by returning no answer or a null address — used for ad-blocking. |
| **Caddy** | A web server known for automatic HTTPS; here used as the homelab's reverse proxy. |
| **Tailscale** | A mesh VPN that creates private networks between devices without complex firewall rules. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:16 AM EST.*
