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

### dnsmasq Drop-In Configs

Two custom drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7/9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients; RPi devices get a dedicated boot prompt.

**`05-raphael-dns.conf`** — Explicit DNS override:

- Pins `raphael.home` to `192.168.1.2`.

### Services & Ports

| Service | Port | Unit | State |
|---------|------|------|-------|
| `pihole-FTL` | 53 | `pihole-FTL.service` | enabled/running |
| `caddy` | 80 | `caddy.service` | enabled/running |

### Installed Packages

The Ansible playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Autossh Tunnel

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** to the Raphael web runner on `ai-master`, using the `maynard` user account.

## 3. Deployment & Wiring

### Ansible Playbook

The node is provisioned via `pihole.yml`, targeting `hosts: pihole` with `become: true`. Key tasks in order:

1. **Install packages** — apt installs autossh, Docker, docker-compose, tailscale.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare IPs.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`.

### Directory Layout

| Path | Owner | Purpose |
|------|-------|---------|
| `/opt/infra` | `maynard` | Base infra directory |
| `/opt/infra/caddy` | `maynard` | Caddy config/data |
| `/opt/infra/pxe` | root | TFTP boot files |

### Network Wiring

- **DNS:** All lab clients point to `192.168.1.2:53` as their resolver. Pi-hole forwards uncached queries to Cloudflare.
- **HTTP:** Caddy listens on port 80, reverse-proxying requests to internal services by hostname.
- **PXE/TFTP:** Port 69 (TFTP) serves netboot.xyz images for bare-metal provisioning of x86 clients.
- **SSH tunnel:** Port 8090 tunneled to `ai-master` for Raphael web runner access.

### Drift Monitoring

The `profile_infra.yaml` tracks three states — `defined` (operator intent), `detected` (machine reality), and `future` (planned work). For `pihole`, all three align at `active` with **zero drift**, confirming the node matches its declared specification exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. |
| **FTL** | Fast Telemetry Layer — the core engine of Pi-hole that handles DNS filtering, query logging, and DHCP. |
| **PXE** | Preboot Execution Environment — a protocol allowing computers to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole embeds it internally. |
| **drop-in config** | A small config file placed in a directory (e.g., `/etc/dnsmasq.d/`) that extends or overrides a larger service's settings without editing the main config. |
| **reverse proxy** | A server that sits in front of backend services, routing incoming HTTP requests to the correct service based on the requested hostname. |
| **Caddy** | A web server known for automatic HTTPS; here used as the homelab's reverse proxy. |
| **autossh** | A program that monitors and automatically restarts SSH tunnels if they drop. |
| **upstream DNS** | The external DNS servers (here Cloudflare) that a resolver forwards queries to when it has no local answer. |
| **sinkhole** | A DNS technique where blocked domains return a non-routable address, preventing ad/tracker connections. |
| **drift** | The difference between declared intent (`defined`) and observed reality (`detected`); zero drift means the system matches its spec. |
| **EFI** |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:02 AM EST.*
