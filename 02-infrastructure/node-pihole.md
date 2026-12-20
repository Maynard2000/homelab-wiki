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

### dnsmasq Drop-in Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them separately.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Pi clients.
- Pi clients receive a "Raspberry Pi Boot" prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` and subdirectories exist, owned by user `maynard`:

- `/opt/infra` — base directory
- `/opt/infra/caddy` — Caddy configuration
- `/opt/infra/caddy/data` — Caddy persistent data

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Autossh Tunnels

One tunnel is configured:

- **`raphael-tunnel`** — SSH tunnel to the Raphael web runner on `ai-master`, forwarding port `8090`. Managed via `autossh` under user `maynard`.

### Ansible Playbook

The node is provisioned by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart on change.
5. **Ensure directory structure** — creates `/opt/infra` tree owned by `maynard`.

Secrets are loaded from `../vars/secrets.yml`.

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected. No future roles are planned. Drift is **none** — the node matches its declared intent exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses that machines use to connect. |
| **FTL** | Faster Than Light — the core engine of Pi-hole that handles DNS query processing, blocking, and caching. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk, useful for installing OSes on bare metal. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot files; much simpler than FTP or HTTP. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server that Pi-hole uses internally to resolve local hostnames and hand out IP addresses. |
| **Reverse Proxy** | A server that sits in front of other services, receiving client requests and forwarding them to the appropriate backend — here, Caddy routes HTTP traffic to the right app. |
| **Autossh** | A tool that wraps SSH to automatically reconnect if the connection drops — used here to maintain a persistent tunnel between nodes. |
| **Tailscale** | A mesh VPN service that creates private, encrypted networks between devices without complex firewall rules. |
| **Drift** | The difference between what a node is *supposed* to be (defined) and what it *actually* is (detected). Zero drift means perfect alignment. |
| **Upstream DNS** | The external DNS servers (here, Cloudflare's `1.1.1.1` and `1.0.0.1`) that Pi-hole queries when it doesn't have a local answer. |
| **Netboot.xyz** | A project providing network-bootable images for multiple OSes, served here via PXE to provision new machines. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; the playbook distinguishes EFI x86-64 clients from legacy BIOS clients for PXE boot files. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:42 PM EST.*
