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

Each hostname also has a `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` entry.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`, deployed by the playbook. It listens on port `80` and routes by `Host` header:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is the only one gated by **basic auth** (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`). All other routes are open on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`. Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac` tag. Boot files: `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI).
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs as user `maynard` and is managed via systemd.

## 3. Deployment & Wiring

### Playbook: `pihole.yml`

The entire stack is provisioned by a single Ansible playbook targeting `hosts: pihole` with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Key tasks in order:**

1. Enable Pi-hole v6 dnsmasq drop-in loading via `pihole-FTL --config misc.etc_dnsmasq_d true`.
2. Set upstream DNS servers to `["1.1.1.1", "1.0.0.1"]` via `pihole-FTL --config dns.upstreams`.
3. Deploy dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`) to `/etc/dnsmasq.d/`, notifying a handler to restart `pihole-FTL`.
4. Create directory structure under `/opt/infra/` (owned by `maynard`): `/opt/infra/caddy`, `/opt/infra/caddy/data`, `/opt/infra/pxe`.
5. Deploy `/opt/infra/caddy/Caddyfile` with the reverse proxy configuration.
6. Set up the autossh tunnel for port `8090` to ai-master.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Autossh tunnel (Raphael) | `8090` | HTTP |
| TFTP (PXE boot) | `69` | TFTP |
| DNS (Pi-hole) | `53` | DNS |

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |
| `pihole_upstreams` | `1.1.1.1`, `1.0.0.1` |

Secrets (auth credentials) are loaded from `../vars/secrets.yml`.

### Tailscale

Tailscale is installed on the Pi-hole node to provide encrypted mesh networking across the homelab. It enables access to services from remote locations without exposing ports to the internet. The autossh tunnel to ai-master operates over this Tailscale mesh, ensuring the Raphael web runner is reachable securely.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:14 AM EST.*
