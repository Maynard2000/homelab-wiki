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
| `02-pxe.conf` | PXE boot server config |
| `05-raphael-dns.conf` | Raphael DNS override |

**`02-pxe.conf`** enables TFTP serving from `/opt/infra/pxe` and configures DHCP boot for:

- **BIOS clients** → `netboot.xyz.kpxe`
- **EFI x86_64 clients** → `netboot.xyz.efi`
- **Raspberry Pi devices** (matched by MAC prefix) → "Raspberry Pi Boot" service

**`05-raphael-dns.conf`** pins `raphael.home` to `192.168.1.2`.

### Reverse Proxy & Tunnels

Caddy runs on port 80 with its data directory at `/opt/infra/caddy/data`. An autossh tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, running under the `maynard` user account.

### Installed Packages

The Ansible playbook ensures these packages are present:

- `autossh` — persistent SSH tunneling
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN connectivity

## 3. Deployment & Wiring

### Service Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| Pi-hole FTL | 53 | `pihole-FTL.service` | enabled/running |
| Caddy | 80 | `caddy.service` | enabled/running |
| Raphael tunnel | 8090 | autossh | active |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh (3600s TTL)
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`
4. **Deploy dnsmasq drop-ins** — copies to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`

Secrets are loaded from `../vars/secrets.yml`.

### Directory Layout

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |
| `/etc/dnsmasq.d/` | root | dnsmasq drop-ins |

### Drift Status

All three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are defined and detected with no future additions planned. The node reports zero drift — defined intent matches detected reality exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot Execution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to network clients |
| **dnsmasq** | Lightweight DNS/DHCP server embedded within Pi-hole |
| **autossh** | Auto-restarting SSH tunnel utility for persistent port forwarding |
| **Caddy** | Web server acting as reverse proxy, handling HTTP routing |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS boot |
| **BIOS** | Basic Input/Output System — legacy firmware boot interface |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `pihole.home`) |
| **Drift** | Mismatch between defined intent and detected reality on a node |
| **Sinkhole** | DNS technique that blocks domains by returning no/corrected answers |
| **netboot.xyz** | Project providing network-bootable OS installer images |
| **TTL** | Time To Live — cache duration before data must be refreshed |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:25 AM EST.*
