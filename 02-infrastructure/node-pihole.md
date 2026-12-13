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
- Raspberry Pi clients get a dedicated "Raspberry Pi Boot" prompt

**`05-raphael-dns.conf`** — Explicit DNS override:
- Pins `raphael.home` to `192.168.1.2`

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|------|---------|
| `/opt/infra/caddy/` | Caddy binary & config |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddyfile & TLS certs |
| `/opt/infra/pxe/` | PXE boot images (TFTP root) |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

---

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

**Task sequence:**

1. Install packages (`apt`)
2. Enable dnsmasq.d loading via `pihole-FTL --config`
3. Set upstream DNS servers
4. Set local DNS host records
5. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`)
6. Create `/opt/infra` directory tree
7. Download Alpine Linux (for PXE provisioning)
8. Configure autossh tunnel to `ai-master` on port 8090

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master` (`192.168.1.102`), enabling local access to the AI/RAG interface.

### Drift Detection

The profile declares two services (`pihole-FTL`, `caddy`) and both are detected running on their expected ports. The `future` list is empty — no planned additions pending. Drift status: **none**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses |
| **FTL** | Fast Telephony Handlers — Pi-hole's core DNS engine (single binary replacing lighttpd/php) |
| **PXE** | Preboot Execution Environment — network boot protocol allowing machines to load an OS without a local disk |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE to download boot images |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; UEFI boots 64-bit OSes |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot |
| **TLD** | Top-Level Domain — the `.home` suffix used for local lab DNS |
| **FQDN** | Fully Qualified Domain Name — complete domain name like `pihole.home` |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network |
| **TTL** | Time To Live — in networking, how long a DNS record is cached; in TLAs, "Too Long; Didn't Read" |
| **Drift** | Discrepancy between declared intent (`defined`) and observed reality (`detected`) |
| **Autossh** | Auto-restarting SSH — maintains persistent tunnels that reconnect on failure |
| **Caddy** | Web server acting as reverse proxy — routes HTTP requests to appropriate backends |
| **RAG** | Retrieval-Augmented Generation — AI technique combining LLMs with document retrieval |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no answer |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:15 PM EST.*
