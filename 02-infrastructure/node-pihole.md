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
- Pi clients get a "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy binary & config |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddyfile & TLS certs |
| `/opt/infra/pxe/` | PXE boot images |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port `8090` to the Raphael web runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`.

---

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Systemd Unit | State |
|---------|------|--------------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

Both services are declared in `profile_infra.yaml` and confirmed running by discovery. No future services are planned.

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key task flow:

1. **Install packages** — apt with cache refresh (3600s TTL)
2. **Enable dnsmasq.d** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstreams** — `pihole-FTL --config dns.upstreams`
4. **Set local hosts** — `pihole-FTL --config dns.hosts`
5. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`
6. **Create directory structure** — `/opt/infra/` tree owned by `maynard`
7. **Download PXE images** — Alpine Linux and netboot.xyz binaries

### Key Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Drift Monitoring

The node's status block tracks three dimensions — `defined` (operator intent), `detected` (machine reality), and `future` (planned work). All three report `active` with `drift: none`, meaning the running system matches the declared profile exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — the core daemon inside Pi-hole that handles DNS resolution and ad-blocking |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware layer that starts your OS |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting hardware |
| **MAC** | Media Access Control — a unique hardware address burned into a network interface card |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS); Caddy manages certificates automatically |
| **SSH** | Secure Shell — encrypted remote-login protocol used for tunneling and administration |
| **Autossh** | Auto-restarting SSH — wraps SSH tunnels in a watchdog that reconnects if the connection drops |
| **Drift** | The gap between what you declared (intent) and what's actually running (reality) |
| **Sinkhole** | A DNS server that blocks requests to known ad/tracker domains, returning no answer |
| **Reverse Proxy** | A server that sits in front of other services, routing incoming HTTP requests to the right backend |
| **Systemd Unit** | A service definition file managed by systemd (Linux's service supervisor) |
| **Ansible Playbook** | A YAML file describing configuration steps to apply to a target machine |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally for resolution |
| **netboot.xyz** | A

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:14 PM EST.*
