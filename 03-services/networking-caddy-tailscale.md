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

Caddy runs as a Docker container. Its `Caddyfile` is deployed to `/opt/infra/caddy/Caddyfile` by the playbook and defines host-based routing:

| Virtual Host | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients. Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) via `dhcp-mac` rules. Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override.

### Autossh Tunnels

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on `ai-master.home`. This tunnel runs under the `maynard` user account and is managed as a systemd service.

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

The playbook ensures the following layout under `/opt/infra/`:

- `/opt/infra/` — root directory, owned by `maynard`
- `/opt/infra/caddy/` — Caddyfile location
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/pxe/` — TFTP root for PXE boot images

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | TCP/UDP |
| Caddy HTTP | `80` | TCP |
| Pi-hole web UI | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

### Tailscale Integration

Tailscale is installed on the Pi-hole node to participate in the encrypted mesh network. This enables remote access to the Pi-hole admin panel and proxied services without exposing them to the public internet. The autossh tunnel to ai-master rides over this Tailscale mesh, keeping the Raphael web runner accessible from anywhere.

### Playbook Execution Order

1. Install packages (`apt`)
2. Enable dnsmasq drop-in loading (`pihole-FTL --config`)
3. Set upstream DNS servers (`pihole-FTL --config`)
4. Deploy dnsmasq drop-in files → notify restart of `pihole-FTL`
5. Create `/opt/infra/` directory structure
6. Deploy `Caddyfile` to `/opt/infra/caddy/`
7. Configure autossh tunnel and systemd service

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows a machine to boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; the firmware

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:11 AM EST.*
