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

All resolve to `192.168.1.2` because Caddy handles the actual routing. Upstream DNS is set to Cloudflare resolvers via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6 also requires explicit enablement of `/etc/dnsmasq.d` drop-in loading:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. Each `Host` header maps to a backend:

| Virtual Host | Backend Target | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials defined in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot logic:
- Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`).
- Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) via `dhcp-mac=set:rpi`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe`.

**`05-raphael-dns.conf`** — Explicit DNS override:
- `address=/raphael.home/192.168.1.2` ensures Raphael resolves locally even if Pi-hole's built-in DNS cache is stale.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH forward from the Pi-hole host to ai-master, exposing port `8090` locally. This allows Caddy to reach the Raphael web runner via `host.docker.internal:8090` without the runner needing a public address.

## 3. Deployment & Wiring

### Packages & Prerequisites

The playbook installs four packages on the Pi-hole host:

- `autossh` — persistent SSH tunneling
- `docker.io` + `docker-compose` — Caddy container runtime
- `tailscale` — mesh VPN

### Directory Structure

The playbook creates under `/opt/infra/`, owned by the `maynard` user:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   └── data/
└── pxe/
```

### Playbook Execution

The entire stack is deployed via a single Ansible playbook:

```bash
ansible-playbook playbooks/pihole.yml
```

Key variables are defined in `vars/secrets.yml` (auth credentials) and inline in the playbook (`pihole_ip`, `family_apps_ip`, `ai_master_ip`, `tunnel_user`). The playbook is idempotent — `pihole-FTL --config` commands use `changed_when` guards, and file copies use `notify: Restart pihole-FTL` only on actual changes.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin (remote) | `8096` | HTTP |
| Immich (remote) | `2283` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Wiki Planner Integration

The wiki planner (`_wiki_planner.py`) watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering regeneration of this page when any of those sources change.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates hostnames (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — lightweight protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used for UEFI boot on x86_64 systems. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot. |
| **MAC** | Media Access Control

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:33 PM EST.*
