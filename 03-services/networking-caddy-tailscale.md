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

Pi-hole v6 is configured entirely via `pihole-FTL --config` commands in the Ansible playbook — no manual edits. Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |
| `kanban.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the single ingress point. Upstream DNS is set to Cloudflare resolvers via:

```
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6 also requires explicit enablement of `/etc/dnsmasq.d` drop-in loading:

```
pihole-FTL --config misc.etc_dnsmasq_d true
```

### Caddy Reverse Proxy

Caddy runs in Docker with its config deployed to `/opt/infra/caddy/Caddyfile`. The routing table:

| Host Header | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials defined in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080`.

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account and is managed as a systemd service. This allows Caddy — running on the Pi-hole host — to reach a service physically hosted on a different machine, without exposing that machine directly to the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures TFTP boot for BIOS and EFI x86_64 clients using netboot.xyz. Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are explicitly excluded via `dhcp-mac` tag matching. TFTP root is `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds a redundant DNS address entry: `address=/raphael.home/192.168.1.2`.

### Tailscale

Tailscale is installed via the playbook (`apt: tailscale`) and provides the encrypted mesh overlay that connects the Pi-hole node to ai-master and other fleet members. It underpins the autossh tunnel and any remote management access.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

Packages installed: `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Directory Structure

The playbook ensures the following layout under `/opt/infra/`:

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/` | Caddyfile and Docker data |
| `/opt/infra/caddy/data` | Caddy persistent data |
| `/opt/infra/caddy/config` | Caddy config store |
| `/opt/infra/pxe` | TFTP boot images |

All owned by `maynard:maynard`, mode `0755`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy HTTP | `80` | TCP |
| Pi-hole admin | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

### Handlers & Idempotency

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler. Pi-hole config commands use `check_mode: false` and `changed_when` guards to remain idempotent across repeated playbook runs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot eXecution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a minimal file-transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI-booted systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:32 AM EST.*
