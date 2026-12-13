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

```
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6 also requires `misc.etc_dnsmasq_d true` to load custom drop-in files from `/etc/dnsmasq.d/`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` and defines routing rules:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `192.168.1.10:8096` | None |
| `immich.home` | `192.168.1.10:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

Caddy runs in Docker with data persisted at `/opt/infra/caddy/data` and config at `/opt/infra/caddy/config`. The `host.docker.internal` references allow Caddy to reach services running directly on the Pi-hole host.

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master (`192.168.1.102`). This tunnel is managed as a systemd service and provides the bridge between Caddy's Docker network and the remote runner.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed:

- **`02-pxe.conf`** — Configures TFTP boot for BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7,9`) clients. Raspberry Pi MAC addresses (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac=set:rpi` tags. Boot files are served from `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry as a redundant DNS path.

---

## 3. Deployment & Wiring

### Packages & Prerequisites

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/` | Caddyfile + Docker data |
| `/opt/infra/caddy/data` | Caddy runtime data |
| `/opt/infra/caddy/config` | Caddy config |
| `/opt/infra/pxe` | PXE boot images |

### Playbook Execution

The entire stack is deployed via `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets (auth hashes, tunnel keys) are loaded from `../vars/secrets.yml`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole FTL | `8080` | HTTP |
| autossh tunnel | `8090` | SSH |
| Jellyfin (remote) | `8096` | HTTP |
| Immich (remote) | `2283` | HTTP |
| Wiki (remote) | `8080` | HTTP |

### Wiki Planner Integration

The wiki planner watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering regeneration of this page when any networking component is modified.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **PXE** | Preboot Execution Environment — boots machines over the network |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used for PXE boot |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS |
| **BIOS** | Basic Input/Output System — legacy firmware interface |
| **FTL** | FTLDNS — Pi-hole's DNS engine (Faster Than Light) |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IPs to clients |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **SSH** | Secure Shell — encrypted remote terminal protocol |
| **TLS** | Transport Layer Security — encrypts network traffic |
| **HTTP** | HyperText Transfer Protocol — foundation of web data

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:15 PM EST.*
