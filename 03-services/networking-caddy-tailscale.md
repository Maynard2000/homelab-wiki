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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` variant (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`. All resolve to `192.168.1.2`.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). The routing table:

| Hostname | Proxied To | Notes |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | Pi-hole admin UI |
| `jellyfin.home` | `family-apps.home:8096` | Media server |
| `immich.home` | `family-apps.home:2283` | Photo manager |
| `raphael.home` | `host.docker.internal:8090` | Basic auth required |
| `wiki.home` | `192.168.1.116:8080` | Wiki service |

The `raphael.home` route is gated by HTTP basic auth using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches client architecture via DHCP option 7 (BIOS) and options 7/9 (EFI x86_64). Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` for BIOS and `netboot.xyz.efi` for EFI from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2` at the dnsmasq level.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel user is `maynard`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook Execution

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/Caddyfile` | Caddy reverse proxy config |
| `/opt/infra/caddy/data` | Caddy persistent data |
| `/etc/dnsmasq.d/02-pxe.conf` | PXE boot drop-in |
| `/etc/dnsmasq.d/05-raphael-dns.conf` | Raphael DNS pin |
| `/opt/infra/pxe` | TFTP root for netboot images |

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| `53` | Pi-hole DNS | UDP/TCP |
| `80` | Caddy reverse proxy | HTTP |
| `69` | TFTP (PXE) | UDP |
| `8090` | Raphael runner (tunneled) | HTTP |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler to apply DNS configuration immediately.

### Wiki Planner Integration

The wiki planner watches for changes in `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering regeneration of this page when any of those sources change.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates hostnames (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network using DHCP + TFTP, before any OS is installed. |
| **TFTP** | Trivial File Transfer Protocol — lightweight protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the playbook serves a separate boot image for EFI clients. |
| **BIOS** | Basic Input/Output System — legacy firmware interface; matched via DHCP option 7, arch code `0`. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses and boot parameters to clients on the network. |
| **TLD** | Top-Level Domain — here `.home` is used as a private TLD for local services. |
| **FTL** | Pi-hole's Fast Telemetry Layer — the core daemon that handles DNS filtering and query logging. |
| **C

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:17 AM EST.*
