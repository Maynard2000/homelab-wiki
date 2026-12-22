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

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled via:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

| File | Purpose |
|------|---------|
| `02-pxe.conf` | PXE boot + TFTP serving |
| `05-raphael-dns.conf` | Explicit Raphael DNS pin |

**PXE configuration (`02-pxe.conf`):**

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`.
- Raspberry Pis get a dedicated "Raspberry Pi Boot" PXE service prompt.

### Installed Packages

The [Ansible](/glossary#ansible) playbook ensures these are present:

- `autossh` — persistent SSH tunnel management
- `docker.io` + `docker-compose` — container runtime
- `tailscale` — mesh VPN overlay

### Directory Structure

The playbook creates `/opt/infra` with subdirectories owned by user `maynard`:

- `/opt/infra/caddy` — Caddy config root
- `/opt/infra/caddy/data` — Caddy data persistence

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Autossh Tunnel

A persistent tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master.home`. This is managed by `autossh` under user `maynard`.

### Ansible Playbook

The node is provisioned via `pihole.yml`:

- **Target host:** `pihole`
- **Privilege escalation:** `become: true`
- **Secrets:** loaded from `../vars/secrets.yml`
- **Key variables:**
  - `pihole_ip: "192.168.1.2"`
  - `ai_master_ip: "ai-master.home"`
  - `tunnel_user: "maynard"`

**Task flow:**

1. Install packages ([autossh](/glossary#autossh), docker, tailscale)
2. Enable Pi-hole v6 dnsmasq.d loading
3. Configure upstream DNS servers
4. Deploy dnsmasq drop-in files (notifies restart of `pihole-FTL`)
5. Create `/opt/infra` directory structure
6. Set up autossh tunnel configuration

### Drift Detection

The `profile_infra.yaml` tracks three states — `defined` (operator intent), `detected` (observed reality), and `future` (planned work). For `pihole`, all three align at `active` with **zero drift**, meaning the running services match the declared configuration exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **PXE** | Preboot Execution Environment — allows a machine to boot from the network instead of local storage. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering and query logging. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used during PXE boot to transfer boot files. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used for UEFI boot on x86_64 systems. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop. |
| **Tailscale** | A mesh VPN service that creates private encrypted networks between devices. |
| **Drift** | The difference between declared configuration (intent) and observed state (reality). |
| **MAC prefix** | The first half of a MAC address, used to identify hardware vendors or device classes. |
| **netboot.xyz** | A PXE boot menu that lets you choose from many OS installers over the network. |
| **Sinkhole** | A DNS technique where blocked domains resolve to a non-routable address, preventing ad/malware connections. |
| **Reverse proxy** | A server that sits in front of other services, routing incoming requests to the correct backend. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:42 AM EST.*
