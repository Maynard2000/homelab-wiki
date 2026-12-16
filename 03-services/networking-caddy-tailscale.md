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

Caddy runs in Docker and is deployed via the playbook to `/opt/infra/caddy/Caddyfile`. The routing table:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients. Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds a static address override: `address=/raphael.home/192.168.1.2`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account and is managed as a systemd service.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook Execution

The entire stack is provisioned by `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Directory Structure

The playbook creates under `/opt/infra/`:

- `/opt/infra/` — root infra directory
- `/opt/infra/caddy/` — Caddyfile and config
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/pxe/` — TFTP root for netboot images

All owned by `maynard:maynard`, mode `0755`.

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `80` | Caddy reverse proxy | HTTP |
| `69` | TFTP (PXE boot) | UDP |
| `8090` | Raphael tunnel | SSH fwd |

### Change Detection

The playbook uses `notify: Restart pihole-FTL` on dnsmasq drop-in changes, ensuring DNS config reloads automatically. Pi-hole v6 config commands use `check_mode: false` to remain idempotent without triggering false change reports.

### Tailscale Integration

Tailscale is installed and provides the encrypted mesh overlay. The autossh tunnel leverages this mesh to reach `ai-master.home` securely without exposing ports on the public internet or router.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a minimal file-transfer protocol used by PXE clients to download boot images. |
| **Caddy** | A web server that acts as a reverse proxy, routing requests to different backends based on hostname. |
| **Reverse Proxy** | A server that sits in front of backend services, forwarding client requests to the appropriate one. |
| **Autossh** | A tool that wraps SSH to create automatically-reconnecting tunnels when connections drop. |
| **Mesh VPN** | A peer-to-peer encrypted network where every node can talk to every other node directly. |
| **Tailscale** | A mesh VPN product that creates

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:24 PM EST.*
