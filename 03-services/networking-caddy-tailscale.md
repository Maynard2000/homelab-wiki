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
| `kanban-dev.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Each `.home` name also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` entry.

Upstream DNS is set to Cloudflare resolvers via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

A dnsmasq drop-in (`05-raphael-dns.conf`) adds an explicit `address=/raphael.home/192.168.1.2` override for redundancy.

### Caddy Reverse Proxy

Caddy runs as a Docker container with its Caddyfile deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). The routing table:

| Host Header | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |
| `:80` (default) | `host.docker.internal:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials (`raphael_auth_user` / `raphael_auth_hash`) stored in `secrets.yml`.

### PXE Boot (dnsmasq)

The `02-pxe.conf` drop-in enables TFTP serving from `/opt/infra/pxe` and matches client architecture via DHCP option 79:

- **BIOS** (arch `0`) → `netboot.xyz.kpxe`
- **EFI x86_64** (arch `7`, `9`) → `netboot.xyz.efi`

Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from PXE boot via `tag:!rpi`, preventing conflicts with Pi-specific boot protocols.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on `ai-master.home`. This allows Caddy to reach the runner via `host.docker.internal:8090` without exposing the runner directly on the LAN.

## 3. Deployment & Wiring

### Packages & Prerequisites

The playbook installs four packages via `apt`:

- `autossh` — persistent SSH tunnel
- `docker.io` + `docker-compose` — Caddy container runtime
- `tailscale` — mesh VPN

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by user `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   └── data/
└── pxe/
```

### Playbook Execution

The playbook `pihole.yml` targets the `pihole` host group with `become: true` (root). It loads secrets from `../vars/secrets.yml` and executes in order:

1. Install packages
2. Enable Pi-hole v6 dnsmasq.d loading (`misc.etc_dnsmasq_d true`)
3. Set upstream DNS servers
4. Deploy dnsmasq drop-ins (`02-pxe.conf`, `05-raphael-dns.conf`)
5. Create `/opt/infra` directory tree
6. Deploy Caddyfile
7. Configure autossh tunnel

Changes to dnsmasq drop-ins trigger a `Restart pihole-FTL` handler.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (HTTP) | `80` | TCP |
| Pi-hole admin | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| Jellyfin (remote) | `8096` | TCP |
| Immich (remote) | `2283` | TCP |
| TFTP (PXE) | `69` | UDP |
| DNS | `53` | UDP/TCP |

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses that machines use to connect. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot an operating system

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:02 PM EST.*
