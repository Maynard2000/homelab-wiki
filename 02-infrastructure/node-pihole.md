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

| FQDN (cont.) | Purpose |
|--------------|---------|
| `wiki.home` | Knowledge base |
| `kanban.home` | Kanban board |
| `kanban-dev.home` | Kanban dev instance |
| `telemetry.maynard-homelab.dev` | Telemetry endpoint |

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from netboot.xyz.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories for Caddy (`/opt/infra/caddy`, `/opt/infra/caddy/data`) owned by user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and defines all configuration as playbook variables (`pihole_upstreams`, `pihole_hosts`, `dnsmasq_configs`, `autossh_tunnels`).

Key task flow:

1. Install packages (`apt` with cache refresh).
2. Enable Pi-hole v6 dnsmasq.d loading via CLI.
3. Set upstream DNS servers via `pihole-FTL --config dns.upstreams`.
4. Deploy dnsmasq drop-in files (notifies handler to restart `pihole-FTL`).
5. Create `/opt/infra` directory structure.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`. This provides access to the AI/RAG interface through the pihole node.

### Network Wiring

| Function | Protocol | Port | Direction |
|----------|----------|------|-----------|
| DNS resolution | UDP/TCP | 53 | Inbound (all lab) |
| HTTP reverse proxy | TCP | 80 | Inbound |
| PXE/TFTP boot | UDP | 69 | Inbound (provisioning) |
| Raphael tunnel | TCP | 8090 | Outbound to `ai-master` |

### Drift Monitoring

The `profile_infra.yaml` tracks three states:

- **Defined:** `active` (operator intent)
- **Detected:** `active` (machine-observed)
- **Future:** `active` (planned)
- **Drift:** `none`

All three defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are confirmed detected. No future roles are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering, query logging, and DHCP. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the boot standard on most current hardware. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for hardware initialization before OS boot. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — used for persistent tunnels. |
| **Caddy** | A web server often used as a reverse proxy, handling HTTP routing and TLS termination. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) in the IaC state model. |
| **IaC** | Infrastructure as Code — managing server configuration through declarative code (here, Ansible playbooks and YAML profiles). |
| **MAC prefix** | The first half of a MAC address identifying the hardware manufacturer; used here to detect Raspberry Pi devices. |
| **netboot.xyz** | A PXE boot menu that lets machines choose which OS or tool to boot from the network. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like DNS, PXE, or EFI. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:41 PM EST.*
