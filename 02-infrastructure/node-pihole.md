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

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`).
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`, excluding Raspberry Pis.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Reverse Proxy & Tunnels

- **Caddy** serves as the HTTP reverse proxy on port 80, with config and data under `/opt/infra/caddy/`.
- **autossh tunnel** (`raphael-tunnel`) forwards port 8090 to the Raphael web runner on `ai-master`, running under user `maynard`.

### Installed Packages

The Ansible playbook ensures these are present: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

## 3. Deployment & Wiring

### Service Summary

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | root | TFTP boot files |

### Ansible Playbook

The node is provisioned via `pihole.yml`, which targets `hosts: pihole` with `become: true`. Key tasks:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — ensures `/opt/infra` tree exists with correct ownership.

Secrets are loaded from `../vars/secrets.yml`.

### Drift Monitoring

The `profile_infra.yaml` tracks three states:

- **Defined:** operator-authored intent (all three roles declared).
- **Detected:** machine-observed reality (all three roles confirmed running).
- **Future:** planned work (empty — no pending changes).

Drift is **none** — intent and reality are in sync.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **DNS** | Domain Name System — translates human-readable domain names (like `wiki.home`) into IP addresses. |
| **FTL** | Fork The Lighttpd — the core DNS engine of Pi-hole that replaces dnsmasq internally. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used during PXE boot to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used for booting on UEFI systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting computers. |
| **MAC** | Media Access Control — a unique hardware identifier assigned to network interfaces. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **autossh** | A wrapper around SSH that automatically reconnects if the connection drops — ideal for persistent tunnels. |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole embeds it internally and supports drop-in configs in `/etc/dnsmasq.d/`. |
| **Caddy** | A web server and reverse proxy that automatically handles TLS certificates and HTTP routing. |
| **systemd** | The init system and service manager on modern Linux; manages which services start at boot and stay running. |
| **Ansible** | An automation tool that configures servers by running declarative "playbooks" (YAML files of tasks). |
| **Drift** | The difference between what you *intended* a system to be (defined) and what it *actually is* (detected). |
| **Tailscale** | A mesh VPN

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:54 AM EST.*
