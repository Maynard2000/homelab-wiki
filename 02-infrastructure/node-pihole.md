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
- **[dnsmasq](/glossary#dnsmasq) drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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

### dnsmasq Drop-in Files

Pi-hole v6's built-in dnsmasq is extended via drop-in configs deployed to `/etc/dnsmasq.d/`. The playbook enables this with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

Two drop-in files are managed:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`) and UEFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients from `192.168.1.2`.
- Logs [DHCP](/glossary#dhcp) activity.

**`05-raphael-dns.conf`** — Custom DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The [Ansible](/glossary#ansible) playbook ensures these packages are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

The playbook creates `/opt/infra/` owned by user `maynard`, with subdirectories for Caddy configuration (`/opt/infra/caddy`, `/opt/infra/caddy/data`) and PXE boot files (`/opt/infra/pxe`).

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master.home`. This is managed via `autossh` under user `maynard`.

### Ansible Playbook

The node is provisioned by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra/` tree owned by `maynard`.

Secrets are loaded from `../vars/secrets.yml`.

### Drift Monitoring

The `profile_infra.yaml` tracks defined vs. detected state for all services. Current drift is **none** — both `pihole-FTL` and `caddy` are defined as enabled and detected as running on their expected ports.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **FTL** | Fast Telemetry Layer — Pi-hole's core DNS engine |
| **PXE** | Preboot Execution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **UEFI** | Unified Extensible Firmware Interface — modern BIOS replacement |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to network clients |
| **MAC** | Media Access Control — unique hardware address of a network interface |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **autossh** | Auto-restarting SSH — maintains persistent tunnels through failures |
| **Tailscale** | WireGuard-based mesh VPN for private networking |
| **Caddy** | Web server / reverse proxy with automatic HTTPS |
| **dnsmasq** | Lightweight DNS forwarder and DHCP server (built into Pi-hole) |
| **Drift** | Mismatch between defined (desired) and detected (actual) state |
| **Sinkhole** | DNS technique that blocks unwanted domains by returning no answer |
| **netboot.xyz** | Project providing network-bootable OS installers via PXE |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:06 PM EST.*
