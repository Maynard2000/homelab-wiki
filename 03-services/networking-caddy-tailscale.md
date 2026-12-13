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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Upstream DNS is set to Cloudflare resolvers via `pihole-FTL --config dns.upstreams`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the playbook. It defines host-based routing:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family_apps:8096` | None |
| `immich.home` | `family_apps:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also proxies to `host.docker.internal:8080` (Pi-hole admin). Only `raphael.home` is gated behind HTTP basic auth, with credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### Autossh Tunnels

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on ai-master (`192.168.1.102`). The tunnel runs under the `maynard` user account and is managed as a systemd service.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac` tag matching.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

Pi-hole v6's `/etc/dnsmasq.d` loading is enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`.

---

## 3. Deployment & Wiring

### Packages & Prerequisites

The playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale` via apt. The `/opt/infra` directory tree is created with ownership set to `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   ├── data/
│   └── config/
└── pxe/
```

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Pi-hole admin (FTL) | `8080` | HTTP |
| Caddy reverse proxy | `80` | HTTP |
| Autossh → Raphael | `8090` | HTTP |
| TFTP (PXE) | `69` | TFTP |
| DNS | `53` | UDP/TCP |

### Playbook Execution

The entire stack is provisioned by `pihole.yml`, targeting `hosts: pihole` with `become: true`. It pulls secrets from `../vars/secrets.yml` and uses these key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

dnsmasq drop-in changes trigger a `Restart pihole-FTL` handler. The Caddyfile is deployed as a static file copy — no templating — keeping the config deterministic and auditable.

### Tailscale Integration

Tailscale is installed on the Pi-hole node to provide encrypted mesh access. This allows services behind the Pi-hole (Caddy, Pi-hole admin) to be reachable from remote devices without exposing ports on the local network router.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol that lets a machine boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a minimal file-transfer protocol used by PXE clients to download boot images. |
| **FTL** | Pi-hole's core engine (FTL stands for "Faster than light") — handles DNS filtering, querying, and logging. |
| **Caddy** | A web server that doubles as a reverse proxy, automatically routing requests based on hostname. |
| **Reverse Proxy** | A server that sits in front of backends, forwarding client requests to the right service based on the URL or hostname. |
| **Autossh** | A tool that wraps SSH to create

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:34 AM EST.*
