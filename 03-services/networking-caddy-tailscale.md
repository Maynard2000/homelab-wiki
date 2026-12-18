# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers five core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`ai-master.home`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.
- **Kanban boards** — `kanban.home` and `kanban-dev.home` resolve through Pi-hole and are proxied via Caddy.

The architecture is layered. Pi-hole sits at the DNS layer, mapping every `.home` service to `192.168.1.2`. Caddy then inspects the `Host` header and proxies to the real backend — which may be on the same host, on `family_apps` (`family-apps.home`), or through an SSH tunnel to ai-master.

A request to `http://raphael.home` flows:

> Client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

## 2. Configuration & Components

### DNS & Hosts

Pi-hole v6 is configured entirely via `pihole-FTL --config` commands in the Ansible playbook — no manual edits. The playbook first enables dnsmasq drop-in loading (`misc.etc_dnsmasq_d true`), then sets upstream DNS servers. Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |
| `kanban.home` | `192.168.1.2` |
| `kanban-dev.home` | `192.168.1.2` |

Each hostname also has a `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), providing a parallel DNS namespace for external or dev contexts.

### Caddy Reverse Proxy

Caddy runs inside Docker on the Pi-hole host. Its `Caddyfile` is deployed by the playbook to `/opt/infra/caddy/Caddyfile` and defines routing rules:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). All other routes are open on the LAN.

### PXE Boot Drop-in

The file `/etc/dnsmasq.d/02-pxe.conf` configures TFTP-based network booting:

- **BIOS clients** (`option:client-arch,0`) receive `netboot.xyz.kpxe`.
- **EFI x86_64 clients** (`option:client-arch,7` or `9`) receive `netboot.xyz.efi`.
- **Raspberry Pi MACs** (prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac=set:rpi` tags.
- TFTP root is `/opt/infra/pxe`.

A second drop-in, `05-raphael-dns.conf`, adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

### Autossh Tunnel

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on `ai-master.home`. This tunnel runs under the `maynard` user account and is managed as a systemd service, ensuring persistent connectivity even across network interruptions.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` owned by `maynard`, with subdirectories:

- `/opt/infra/caddy/` — Caddyfile and config
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/pxe/` — PXE boot images

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | TCP/UDP |
| Caddy reverse proxy | `80` | HTTP |
| Pi-hole web UI | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP (SSH fwd) |
| TFTP (PXE) | `69` | UDP |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler, ensuring DNS configuration changes take effect immediately after playbook runs.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows a machine to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used to deliver boot files over the network. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used by most current UEFI systems. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for older PCs. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication. |
| **TLD** | Top-Level Domain — the suffix of a domain name (e.g., `.home`, `.dev`). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:03 PM EST.*
