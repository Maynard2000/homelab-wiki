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
- **dnsmasq drop-in configs** extend Pi-hole's built-in dnsmasq for [PXE](/glossary#pxe) boot and custom [DNS](/glossary#dns) records.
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

Pi-hole v6's built-in dnsmasq is extended via drop-in configs in `/etc/dnsmasq.d/`. The playbook enables this with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

Two drop-in files are deployed:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them separately.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2` to non-RPi clients.

**`05-raphael-dns.conf`** — Custom DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` and subdirectories (`/opt/infra/caddy`, `/opt/infra/caddy/data`) exist, owned by user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Ansible Playbook (`pihole.yml`)

The playbook targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key tasks:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstreams** — `pihole-FTL --config dns.upstreams` with JSON array.
4. **Deploy dnsmasq drop-ins** — copy to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
5. **Ensure directory structure** — `/opt/infra` tree owned by `maynard`.

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using user `maynard`.

### Drift Monitoring

The node's status is tracked across three dimensions in `profile_infra.yaml`:

- **Defined:** operator-authored intent (active)
- **Detected:** machine-observed reality (active)
- **Future:** planned work (active, no pending changes)

[Drift](/glossary#drift) is **none** — all three states align.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. |
| **PXE** | Preboot Execution Environment — protocol for booting a machine over the network instead of from local storage. |
| **FTL** | Fast Telemetry Layer — the core DNS engine inside Pi-hole that replaces dnsmasq in v5+; handles query resolution, blocking, and logging. |
| **dnsmasq** | Lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally, and drop-in configs in `/etc/dnsmasq.d/` extend its behavior. |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used during PXE boot to deliver boot images to clients. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; UEFI firmware uses `.efi` boot files. |
| **BIOS** | Basic Input/Output System — legacy firmware interface; uses `.kpxe` boot files for network booting. |
| **autossh** | Utility that maintains a persistent SSH tunnel, automatically reconnecting if the connection drops. |
| **Caddy** | Web server and reverse proxy that automatically manages TLS certificates; here it routes HTTP traffic on port 80. |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state; `none` means the node matches its declared configuration. |
| **Sinkhole** | DNS technique where blocked domains resolve to `0.0.0.0` or a null address, effectively "swallowing" the request. |
| **MAC prefix** | First half of a MAC address (e.g., `dc:a6:32`) identifying the hardware manufacturer; used here to detect Raspberry Pi devices. |
| **netboot.xyz** | Project providing universal network boot menus; serves as the PXE boot payload for x86 machines in this lab. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:55 PM EST.*
