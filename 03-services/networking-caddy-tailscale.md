# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers four core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`ai-master.home`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.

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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` record.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by hostname:

| Virtual Host | Proxies To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). All other routes are open on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two custom dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe` and serves `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI x86_64) via DHCP. Raspberry Pi MAC address prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac` match sets, since Pis use their own boot protocol.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level, ensuring resolution even if Pi-hole's internal host list is cleared.

### Autossh Tunnels

The `raphael-tunnel` is an autossh systemd service that maintains a persistent SSH tunnel from the Pi-hole host to ai-master, forwarding local port `8090` to the Raphael web runner. The tunnel user is `maynard`. Autossh handles reconnection automatically, ensuring the Caddy proxy always has a live backend.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` with subdirectories for `caddy`, `caddy/data`, and `pxe`, all owned by the `tunnel_user`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | SSH fwd |
| TFTP (PXE) | `69` | TFTP |
| DNS | `53` | UDP/TCP |

### Service Dependencies

Pi-hole-FTL must be restarted after dnsmasq drop-in changes (handled via Ansible `notify`). Caddy depends on Docker being available. The autossh tunnel depends on SSH key access to ai-master and Tailscale routing being active.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **PXE** | Preboot eXecution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **FTL** | FTLDNS — Pi-hole's DNS engine (Faster Than Light) |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to clients |
| **TLD** | Top-Level Domain — the `.home` suffix in local DNS |
| **Mesh** | Peer-to-peer network topology where each node connects directly |
| **Reverse Proxy** | Server that forwards client requests to backend services |
| **Basic Auth** | HTTP authentication using username

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:58 PM EST.*
