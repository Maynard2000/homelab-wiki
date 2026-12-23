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

Pi-hole v6's built-in dnsmasq is extended via drop-in configs in `/etc/dnsmasq.d/`. The playbook enables this with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

Two drop-in files are deployed:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`), EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them separately.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` for BIOS and `netboot.xyz.efi` for EFI clients (excluding Raspberry Pis).

**`05-raphael-dns.conf`** — Custom DNS override:

- Pins `raphael.home` to `192.168.1.2` via `address=/raphael.home/192.168.1.2`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

Under `/opt/infra/`, owned by user `maynard`:

- `/opt/infra/` — base directory
- `/opt/infra/caddy/` — Caddy configuration
- `/opt/infra/caddy/data/` — Caddy persistent data

### Autossh Tunnel

A tunnel named `raphael-tunnel` forwards port 8090 to the Raphael web runner on `ai-master`, providing remote access to the AI/RAG interface through the pihole node.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is provisioned via `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `tunnel_user` | `maynard` |
| `ai_master_ip` | `ai-master.home` |
| `family_apps_ip` | `family-apps.home` |

The playbook loads secrets from `../vars/secrets.yml`.

### Playbook Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Enable dnsmasq drop-in loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Configure upstream DNS** — `pihole-FTL --config dns.upstreams` set to Cloudflare.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership.

### Drift Detection

The `profile_infra.yaml` tracks three states:

- **Defined:** operator-authored intent (authoritative).
- **Detected:** machine-observed reality (read-only, refreshed by discovery).
- **Future:** planned work (excluded from drift calculations).

For `pihole`, all three states report `active` with **no drift**. Both `pihole-FTL` and `caddy` are defined as enabled and detected as running. No future services are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network rather than a local disk. |
| **FTL** | Fast Telemetry Layer — the core DNS engine inside Pi-hole that handles query resolution, blocking, and logging. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server. Pi-hole embeds dnsmasq internally and extends it with blocklists. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during PXE boot to deliver boot images to clients. |
| **Caddy** | A web server and reverse proxy that automatically manages TLS certificates. Here it handles HTTP routing on port 80. |
| **autossh** | A program that starts SSH connections and automatically restarts them if they drop — used here to maintain a persistent tunnel. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; the playbook serves separate boot files for EFI and BIOS clients. |
| **Drift** | The difference between what the operator intends (defined) and what the machine actually reports (detected). Zero drift means perfect alignment. |
| **Sinkhole** | In networking, a sinkhole is a DNS server that blocks or redirects requests for known ad/tracking domains, effectively "sinking" them. |
| **MAC prefix** | The first half of a MAC address (e.g., `dc:a6:32`), which identifies the hardware manufacturer. Used here to

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:29 PM EST.*
