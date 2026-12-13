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

The playbook also enables Pi-hole v6's loading of `/etc/dnsmasq.d` drop-ins with `pihole-FTL --config misc.etc_dnsmasq_d true`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (owned by `maynard`, mode `0644`). Each `Host` header routes to a distinct backend:

| Domain | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `192.168.1.10:8096` | None |
| `immich.home` | `192.168.1.10:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also proxies to `host.docker.internal:8080` (Pi-hole admin). Only `raphael.home` is gated behind HTTP basic auth, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master (`192.168.1.102`). This is why Caddy proxies `raphael.home` to `host.docker.internal:8090` — the tunnel terminates on the Pi-hole host, and Docker reaches it via the host gateway.

### PXE Boot (dnsmasq Drop-ins)

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `dhcp-mac=set:rpi`. Boot files `netboot.xyz.kpxe` and `netboot.xyz.efi` are served from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

---

## 3. Deployment & Wiring

### Packages & Prerequisites

The playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale` via apt.

### Directory Structure

All infrastructure files live under `/opt/infra`, owned by `maynard`:

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/` | Caddyfile + data/config dirs |
| `/opt/infra/pxe/` | TFTP root for netboot.xyz |

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| autossh tunnel (Raphael) | `8090` | HTTP |
| Jellyfin (family_apps) | `8096` | HTTP |
| Immich (family_apps) | `2283` | HTTP |
| wiki.home | `8080` | HTTP |

### Playbook Execution

The entire stack is provisioned by `pihole.yml`, targeting the `piole` host group with `become: true`. Variables are loaded from `../vars/secrets.yml`. The playbook is idempotent — `pihole-FTL --config` commands use `check_mode: false` and `changed_when` guards. dnsmasq drop-in changes trigger a `Restart pihole-FTL` handler.

### Tailscale

Tailscale is installed but configured at the OS level (not in this playbook). It provides the encrypted mesh overlay that allows remote devices to reach `.home` services without exposing ports to the internet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used by PXE to download boot files. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used for UEFI boot. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface. |
| **FTL** | Pi-hole's "Faster Than Light" engine — the core DNS resolver daemon (`pihole

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:54 PM EST.*
