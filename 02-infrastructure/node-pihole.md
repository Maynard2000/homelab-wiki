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

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Reverse Proxy & Tunnels

- **Caddy** serves as the HTTP reverse proxy on port 80, with config and data stored under `/opt/infra/caddy/`.
- **autossh tunnel** (`raphael-tunnel`) forwards port 8090 to the Raphael web runner on `ai-master`, running under the `maynard` user.

### Installed Packages

The Ansible playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN for remote access

## 3. Deployment & Wiring

### Service Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| autossh tunnel | 8090 | (systemd user) | active |

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
├── pxe/
```

All owned by user `maynard`.

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, triggers `pihole-FTL` restart on change.
5. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership.

Secrets are loaded from `../vars/secrets.yml`.

### Drift Monitoring

The `profile_infra.yaml` tracks three state dimensions:

| Dimension | Value |
|-----------|-------|
| defined | active |
| detected | active |
| future | active |
| drift | none |

All defined roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are confirmed detected. No future roles are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Forked The Daemon — Pi-hole's core DNS engine that replaced the older `dnsmasq`-only approach in v6. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to deliver boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; UEFI systems use `.efi` boot files. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for PC hardware initialization. |
| **MAC** | Media Access Control — a unique hardware identifier assigned to network interfaces, used here to classify device types. |
| **autossh** | A program that launches SSH and automatically restarts the connection if it drops — ideal for persistent tunnels. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally and supports drop-in configs in `/etc/dnsmasq.d/`. |
| **Caddy** | A web server and reverse proxy known for automatic HTTPS; here it routes HTTP traffic to internal services. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) — zero drift means the system matches its spec. |
| **Sinkhole** | A DNS technique where blocked domains resolve to `0.0.0.0` or a null address, effectively "swallowing" unwanted traffic. |
| **Tailscale** | A mesh VPN that creates a private encrypted network between devices without traditional VPN configuration. |
| **netboot.xyz** | A PXE boot menu that lets you choose from many OS installers and tools over the network. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:10 AM EST.*
