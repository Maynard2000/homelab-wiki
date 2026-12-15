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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant. Additional entries include `telemetry.maynard-homelab.dev` and `kanban-dev.home`.

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (client-arch 0) and EFI x86_64 (client-arch 7, 9) boot types.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` for BIOS and `netboot.xyz.efi` for EFI clients (excluding Raspberry Pis).

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` and subdirectories (`/opt/infra/caddy`, `/opt/infra/caddy/data`) exist, owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Ensure directory structure** — create `/opt/infra` tree.
6. **Configure autossh tunnel** — `raphael-tunnel` on port 8090 to `ai-master`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master.home`, allowing local access to the AI interface through the Pi-hole node.

### Variables

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |
| `family_apps_ip` | `family-apps.home` |

Secrets are loaded from `../vars/secrets.yml`.

### Drift Monitoring

The `profile_infra.yaml` tracks defined vs. detected state. For `pihole`, all three roles (`dns-sinkhole`, `reverse-proxy`, `pxe-boot-server`) are both defined and detected. Both services (`pihole-FTL`, `caddy`) are defined as enabled and detected as running. Drift is **none**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Forked The Lighttpd — Pi-hole's core DNS engine that replaces dnsmasq's traditional role while still loading dnsmasq drop-in configs. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from the network instead of local storage, used here for bare-metal provisioning. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the x86_64 EFI boot files are served to UEFI-mode machines. |
| **BIOS** | Basic Input/Output System — legacy firmware interface; client-arch 0 identifies BIOS-mode boot requests. |
| **MAC** | Media Access Control — a unique hardware address assigned to network interfaces; used here to identify Raspberry Pi devices. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **autossh** | A wrapper around SSH that automatically restarts the connection if it drops, ideal for persistent tunnels. |
| **drift** | The difference between defined (intended) state and detected (actual) state in the homelab's IaC tracking. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files rather than manual setup. |
| **sinkhole** | A DNS technique where queries for known ad/tracker domains are blocked (returned as NXDOMAIN or 0.0.0.0). |
| **reverse proxy** | A server that forwards HTTP requests to appropriate backend services based on the requested hostname. |
| **dnsmasq** | A lightweight DNS/DHCP server embedded within Pi-hole; drop-in configs in `/etc/dnsmasq.d/` extend its behavior. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:33 AM EST.*
