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

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot configuration:

- Matches BIOS (`client-arch 0`), EFI x86-64 (`client-arch 7, 9`)
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`

**`05-raphael-dns.conf`** — Explicit DNS override:

- `address=/raphael.home/192.168.1.2`

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config root |
| `/opt/infra/caddy/data` | `maynard` | Caddy data store |
| `/opt/infra/pxe` | — | PXE/TFTP boot files |

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, authenticated as user `maynard`.

## 3. Deployment & Wiring

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Ansible Playbook

The node is managed by `pihole.yml`, which targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml` and performs:

1. **Package installation** — apt with cache refresh (3600s [TTL](/glossary#ttl))
2. **Pi-hole v6 config** — enables `/etc/dnsmasq.d` loading, sets upstreams via CLI
3. **dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf`, notifies handler to restart `pihole-FTL`
4. **Directory scaffolding** — ensures `/opt/infra` tree exists with correct ownership
5. **[Autossh](/glossary#autossh) tunnel** — deploys and manages the Raphael tunnel service

### Drift Detection

The `profile_infra.yaml` tracks defined vs. detected state. For `pihole`, both defined and detected services (`pihole-FTL:53`, `caddy:80`) are in `running` state with zero drift. No future services are planned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network instead of local storage, used here for bare-metal provisioning. |
| **FTL** | Fast Telemetry Layer — the core daemon of Pi-hole that handles DNS filtering, query logging, and DHCP. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally, and drop-in configs in `/etc/dnsmasq.d/` extend its behavior. |
| **drop-in** | A small configuration file placed in a directory (like `/etc/dnsmasq.d/`) that the main service reads automatically — no need to edit the primary config. |
| **autossh** | A program that wraps SSH to automatically reconnect tunnels if they drop — used here to maintain a persistent port forward. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE clients to download boot images. |
| **Caddy** | A web server and reverse proxy that automatically manages TLS certificates; here it routes HTTP traffic on port 80. |
| **drift** | The difference between what is *defined* (intended state in IaC) and what is *detected* (actual running state on the machine). Zero drift means they match. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation (here, Ansible playbooks and YAML profiles) rather than manual setup. |
| **Tailscale** | A mesh VPN that creates a private network between devices using WireGuard, enabling secure access across locations. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:18 AM EST.*
