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

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE/TFTP boot server config |
| `05-raphael-dns.conf` | Explicit Raphael DNS record |

**`02-pxe.conf`** enables TFTP serving from `/opt/infra/pxe` and configures DHCP boot for three client architectures:

- **BIOS** (client-arch 0) → `netboot.xyz.kpxe`
- **EFI x86_64** (client-arch 7, 9) → `netboot.xyz.efi`
- **Raspberry Pi** devices (matched by MAC prefix) get a dedicated PXE prompt

**`05-raphael-dns.conf`** pins `raphael.home` to `192.168.1.2` explicitly.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
└── pxe/
```

Owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | — | to `ai-master` |

### Ansible Playbook: `pihole.yml`

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — apt with cache refresh (3600s TTL)
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler restarts `pihole-FTL`
5. **Create directory structure** — `/opt/infra` tree owned by `maynard`

### Node Profile (`profile_infra.yaml`)

The node is registered with all three roles matching between defined and detected states. No future roles are planned. No models are loaded. Drift is **none** — the node is fully converged.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`. This provides the homelab's AI interface access path through the DNS gateway.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS resolution, query logging, and ad blocking. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network rather than local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE to deliver boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses and network settings to devices joining a network. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — used here for persistent tunnels. |
| **systemd** | The init system and service manager on Linux; manages which services start at boot and monitors them. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means the node matches its spec. |
| **upstream DNS** | The external DNS servers (here, Cloudflare) that Pi-hole forwards unresolved queries to. |
| **sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, preventing ad/malware connections. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; EFI x86_64 is the standard boot mode for 64-bit PCs. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC booting. |
| **MAC prefix** | The first half of a MAC address, used to identify device manufacturers (e.g., Raspberry Pi Foundation). |
| **Ansible playbook** | A YAML file defining ordered automation tasks to configure remote systems. |
| **drop-in config** | A small configuration file placed in a directory that extends or overrides a larger service's settings. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:09 PM EST.*
