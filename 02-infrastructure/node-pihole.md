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
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients; RPi clients get a dedicated boot prompt.

**`05-raphael-dns.conf`** — Explicit address record pinning `raphael.home` to `192.168.1.2`.

### Directory Structure

The playbook ensures the following layout under `/opt/infra/`:

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra/caddy/` | `maynard` | Caddy root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/caddy/config` | `maynard` | Caddy config |
| `/opt/infra/pxe` | `maynard` | TFTP boot files |

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`. This is managed via `autossh` to maintain resilience across network interruptions.

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — JSON array via `pihole-FTL --config dns.upstreams`.
4. **Set local DNS hosts** — JSON array via `pihole-FTL --config dns.hosts`.
5. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`.
6. **Create directory structure** — `/opt/infra/` tree owned by `maynard`.

Variables reference `../vars/secrets.yml` for sensitive data. The tunnel user is `maynard`, and the playbook uses templated IPs (`pihole_ip`, `ai_master_ip`, `family_apps_ip`) for portability.

### Drift Monitoring

The node's status block in `profile_infra.yaml` tracks three dimensions:

- **Defined:** `active` (operator intent)
- **Detected:** `active` (machine-observed)
- **Future:** `active` (planned state)
- **Drift:** `none`

No future roles or services are planned — this node is fully converged.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core daemon of Pi-hole that handles DNS filtering and query logging. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI-mode systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC boot (client-arch 0 in DHCP). |
| **MAC** | Media Access Control — a unique hardware address assigned to network interfaces, used here to identify device types. |
| **SSH** | Secure Shell — encrypted remote-login protocol used for the autossh tunnel. |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops. |
| **systemd** | The init system and service manager on modern Linux; manages `pihole-FTL.service` and `caddy.service`. |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **dnsmasq** | A lightweight DNS/DHCP server embedded inside Pi-hole; drop-in configs in `/etc/dnsmasq.d/` extend its behavior. |
| **Caddy** | A web server often used as a reverse proxy — routes HTTP requests to the correct backend service. |
| **Tailscale** | A mesh VPN service that creates private networks between devices without manual port-forwarding. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:42 AM EST.*
