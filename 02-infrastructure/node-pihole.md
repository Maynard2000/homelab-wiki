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
- Raspberry Pi clients get a dedicated boot prompt

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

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
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled |
| `caddy` | 80 | `caddy.service` | enabled |

Both services are detected as **running** and match their defined state — no drift.

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

The playbook performs these operations in sequence:

1. **Install packages** — apt with cache refresh
2. **Enable dnsmasq.d** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstreams** — `pihole-FTL --config dns.upstreams`
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`
6. **Create directory structure** — `/opt/infra/` tree with correct ownership
7. **Download Alpine Linux** — base image for PXE provisioning

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`.

### Drift Detection

The profile declares `drift: none` across all three state dimensions (defined, detected, future). All roles and services are fully aligned — no unplanned services, no missing roles, no pending future work.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Faster Than Light — Pi-hole's core DNS engine that replaces traditional dnsmasq |
| **PXE** | Preboot Execution Environment — booting a machine over the network instead of from local disk |
| **TFTP** | Trivial File Transfer Protocol — simple protocol used during PXE to transfer boot files |
| **UEFI/EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; arch 7 and 9 identify UEFI clients |
| **BIOS** | Basic Input/Output System — legacy firmware interface; arch 0 identifies BIOS clients |
| **MAC** | Media Access Control — unique hardware address burned into a network interface |
| **TTL** | Time To Live — in this wiki context, "Too Long; Didn't Read" (a TL;DR summary) |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like DNS, PXE, UEFI |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Sinkhole** | Deliberately blocking or null-routing unwanted traffic (ads, trackers) at DNS level |
| **Reverse Proxy** | Server that forwards client requests to backend services, hiding internal topology |
| **Autossh** | Auto-restarting SSH — maintains a persistent tunnel that reconnects if dropped |
| **Drop-in** | A small config file placed in a directory that extends a larger service's configuration |
| **IaC** | Infrastructure as Code — managing servers through declarative files rather than manual setup |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:15 AM EST.*
