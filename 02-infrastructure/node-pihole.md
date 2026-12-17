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

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients via `dhcp-boot`.
- RPi clients get a "Raspberry Pi Boot" prompt instead.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/`.

### Installed Packages

The Ansible playbook (`pihole.yml`) installs:

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN for remote access

### Directory Structure

```
/opt/infra/
├── caddy/
│   └── data/
├── pxe/
```

Owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml` targeting `hosts: pihole` with `become: true`. Key tasks:

1. **Package install** — apt with 3600s cache TTL.
2. **Pi-hole v6 config** — CLI commands for `misc.etc_dnsmasq_d` and `dns.upstreams`.
3. **dnsmasq drop-ins** — copy templated configs, notify handler restarts `pihole-FTL`.
4. **Directory scaffolding** — creates `/opt/infra` tree.
5. **Autossh tunnel** — maintains persistent connection to `ai-master` on port 8090 for Raphael web runner access.

### Autossh Tunnel

| Parameter | Value |
|-----------|-------|
| Name | `raphael-tunnel` |
| Target | `ai-master.home` |
| Local port | 8090 |
| User | `maynard` |

This tunnel exposes the Raphael web runner (hosted on `ai-master`) through the pihole node, making it accessible at `localhost:8090` on this machine.

### Drift Monitoring

The `profile_infra.yaml` tracks three states:

- **Defined:** operator intent (all three roles declared)
- **Detected:** machine-observed (all three roles confirmed running)
- **Future:** planned additions (none currently)

Drift is **none** — intent matches reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering and DHCP |
| **PXE** | Preboot Execution Environment — a protocol that lets computers boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current PCs for booting |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **MAC** | Media Access Control — a unique hardware identifier burned into every network interface |
| **SSH** | Secure Shell — encrypted remote-login protocol for administering machines |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops |
| **Tailscale** | A mesh VPN that creates private encrypted networks between devices without port-forwarding |
| **Caddy** | A web server that acts as a reverse proxy, routing HTTP requests to the correct backend service |
| **dnsmasq** | A lightweight DNS/DHCP server that Pi-hole uses internally; drop-in configs extend its behavior |
| **Drift** | The difference between what you *intend* a system to be (defined) and what it *actually is* (detected) |
| **Sinkhole** | Deliberately blocking DNS resolution for known ad/tracker domains, returning no answer |
| **netboot.xyz** | A project providing network-bootable menus that let you install OSes or tools without physical media |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:37 PM EST.*
