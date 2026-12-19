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

Each hostname also has a `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`, deployed by the playbook. It listens on port `80` and routes by `Host` header:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` (auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is gated by **basic auth** (`basic_auth` directive with credentials from `secrets.yml`). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients. Excludes Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`). Enables TFTP rooted at `/opt/infra/pxe` and serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs as user `maynard` and is managed via systemd.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The entire stack is provisioned by a single Ansible playbook targeting the `pihole` host group with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Key variables:**

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

**Task sequence:**

1. Install required packages via `apt`.
2. Enable Pi-hole v6 dnsmasq drop-in loading (`pihole-FTL --config misc.etc_dnsmasq_d true`).
3. Set upstream DNS servers to `1.1.1.1` and `1.0.0.1`.
4. Deploy dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`) — triggers `Restart pihole-FTL` handler.
5. Create `/opt/infra` directory structure (`/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data`).
6. Deploy `/opt/infra/caddy/Caddyfile` with owner `maynard`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | SSH |
| Jellyfin (remote) | `8096` | HTTP |
| Immich (remote) | `2283` | HTTP |
| Wiki (remote) | `8080` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Tailscale Integration

Tailscale is installed on the Pi-hole node and provides encrypted mesh networking across the homelab. It enables access to services from remote locations without exposing ports to the internet. The autossh tunnel to ai-master operates over this mesh network.

### Secrets Management

Sensitive values — `raphael_auth_user`, `raphael_auth_hash` — are stored in `../vars/secrets.yml` and loaded via `vars_files`. These feed into the Caddyfile's `basic_auth` block for the `raphael.home` route.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:31 PM EST.*
