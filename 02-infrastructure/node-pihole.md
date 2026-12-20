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
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom drop-in configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` for BIOS and `netboot.xyz.efi` for EFI clients (excluding Raspberry Pis).

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Reverse Proxy & Tunnels

- **Caddy** runs as a systemd service on port 80, with config and data stored under `/opt/infra/caddy/`.
- **autossh tunnel** (`raphael-tunnel`) forwards port 8090 to the Raphael web runner on `ai-master`, running under user `maynard`.

### Installed Packages

The Ansible playbook ensures these packages are present:

- `autossh` — persistent SSH tunneling
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

## 3. Deployment & Wiring

### Service Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (user-level) | active |

### Directory Structure

The playbook creates and manages:

- `/opt/infra/` — base directory (owner: `maynard`)
- `/opt/infra/caddy/` — Caddy configuration root
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/pxe/` — TFTP root for PXE boot images

### Ansible Playbook

The `pihole.yml` playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Configure upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership
6. **Deploy Caddy config, autossh tunnel, and supporting services**

### Drift Monitoring

The node's status is tracked across three dimensions in `profile_infra.yaml`:

| Dimension | Value |
|-----------|-------|
| defined | active |
| detected | active |
| future | active |
| drift | none |

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected — no gaps.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses that machines use to connect. |
| **FTL** | Forked The Lighttpd — the core DNS engine inside Pi-hole that replaces the original dnsmasq-based resolver. |
| **PXE** | Preboot eXecution Environment — a protocol that lets a computer boot from the network instead of a local disk, used here for bare-metal provisioning. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images to client machines. |
| **dnsmasq** | A lightweight DNS and DHCP server that Pi-hole embeds internally; drop-in `.conf` files in `/etc/dnsmasq.d/` extend its behavior. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI clients use a different boot file (`netboot.xyz.efi`) than legacy BIOS clients. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface on older PCs; PXE serves `netboot.xyz.kpxe` to these clients. |
| **MAC** | Media Access Control — a unique hardware address burned into a network interface; used here to identify Raspberry Pi devices by their MAC prefix. |
| **autossh** | A program that wraps SSH to automatically reconnect tunnels if they drop, ensuring persistent port forwarding. |
| **Caddy** | A web server and reverse proxy that automatically handles TLS certificates; here it routes HTTP traffic on port 80. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state); zero drift means the node matches its spec.

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:29 PM EST.*
