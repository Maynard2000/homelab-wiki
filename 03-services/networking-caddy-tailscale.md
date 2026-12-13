# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers four core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`192.168.1.102`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.

The architecture is layered. Pi-hole sits at the DNS layer, mapping every `.home` service to `192.168.1.2`. Caddy then inspects the `Host` header and proxies to the real backend — which may be on the same host, on `family_apps` (`192.168.1.10`), or through an SSH tunnel to ai-master.

A request to `http://raphael.home` flows:

> Client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

---

## 2. Configuration & Components

### DNS & Hosts

Pi-hole v6 is configured entirely via `pihole-FTL --config` commands in the Ansible playbook — no manual edits. Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Upstream DNS is set to Cloudflare via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

The playbook also enables Pi-hole v6's loading of `/etc/dnsmasq.d` drop-ins (`misc.etc_dnsmasq_d true`), which is required for custom dnsmasq fragments to take effect.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. Each `.home` hostname maps to a specific backend:

| Hostname | Backend Target | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `192.168.1.10:8096` | None |
| `immich.home` | `192.168.1.10:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `host.docker.internal` references point to services running directly on the Pi-hole host (outside Docker), reachable via Docker's host-gateway mechanism. The `raphael.home` route is the only one gated by HTTP basic auth, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

Caddy data and config are persisted under `/opt/infra/caddy/data` and `/opt/infra/caddy/config`, owned by the `maynard` user.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master (`192.168.1.102`). This allows Caddy to reach the runner via `host.docker.internal:8090` without exposing the runner directly on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures TFTP boot for BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac` match sets. Boot files are `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI), served from `/opt/infra/pxe` on `192.168.1.2`.
- **`05-raphael-dns.conf`** — Adds a redundant dnsmasq-level DNS override for `raphael.home` → `192.168.1.2`.

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale` via apt.

---

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

Secrets (basic auth credentials) are loaded from `../vars/secrets.yml`.

### Directory Layout

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   ├── data/
│   └── config/
└── pxe/
```

All directories are owned by `maynard:maynard` with mode `0755`. The Caddyfile is mode `0644`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Autossh tunnel (Raphael) | `8090` | HTTP |
| TFTP (PXE boot) | `69` | TFTP |
| DNS (Pi-hole FTL) | `53` | UDP/TCP |

### Tailscale Integration

Tailscale is installed and provides encrypted mesh networking across the homelab. It works alongside the autossh tunnel — Tailscale handles node-to-node connectivity, while autossh specifically bridges the Raphael web runner port through to Caddy on the Pi-hole host.

### Wiki Planner Watch

The wiki planner (`_wiki_planner.py`) watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering regeneration of this page when any of those sources drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:05 AM EST.*
