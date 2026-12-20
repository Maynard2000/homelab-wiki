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

Each hostname also has a `.maynard-homelab.dev` variant (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`. All resolve to `192.168.1.2`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (owned by `maynard`). It defines these routes:

| Hostname | Proxies To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is the only one gated by **basic auth** (`basic_auth` directive with `{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`). The bare `:80` catch-all also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients. Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Explicit `address=/raphael.home/192.168.1.2` override.

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel user is `maynard`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

## 3. Deployment & Wiring

### Playbook Execution

The entire stack is provisioned by `pihole.yml`, targeting the `piole` host group with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/Caddyfile` | Reverse proxy config |
| `/opt/infra/caddy/data` | Caddy data volume |
| `/etc/dnsmasq.d/02-pxe.conf` | PXE boot drop-in |
| `/etc/dnsmasq.d/05-raphael-dns.conf` | Raphael DNS override |
| `/opt/infra/pxe` | TFTP root for netboot images |

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Caddy (HTTP) | `80` | TCP |
| Pi-hole admin | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |
| DNS | `53` | UDP/TCP |

### Directory Structure

The playbook ensures `/opt/infra`, `/opt/infra/caddy`, and `/opt/infra/caddy/data` exist with owner `maynard` and mode `0755`.

### Wiki Planner Watch

The wiki planner monitors changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering page regeneration when any of these files change.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (like `pihole.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — lightweight file transfer used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware standard on most current PCs. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting PCs. |
| **Caddy** | A web server that acts as a reverse proxy, routing requests to different backends based on hostname. |
| **Reverse Proxy** | A server that sits in front of backend services, forwarding client requests to the right one. |
| **Autossh** | A tool that wraps SSH to create tunnels that automatically reconnect if they drop. |
| **Tailscale** | A mesh VPN that creates encrypted peer-to-peer connections between devices without port forwarding.

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:33 AM EST.*
