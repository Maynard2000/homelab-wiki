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

Caddy runs in Docker with its config deployed to `/opt/infra/caddy/Caddyfile` (owned by `maynard`). The routing table:

| Host Header | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through Tailscale to the Raphael web runner on `ai-master.home`. This is managed as a systemd service under the `maynard` user.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients. Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Packages Installed

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale` via apt.

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   ├── data/
│   └── config/
└── pxe/
```

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `80` | Caddy reverse proxy | HTTP |
| `8080` | Pi-hole admin (Docker) | HTTP |
| `8090` | Raphael runner (tunneled) | HTTP |
| `67/69` | DHCP / TFTP (PXE) | UDP |

### Playbook Task Flow

1. Install packages (apt).
2. Enable Pi-hole v6 dnsmasq.d loading.
3. Set upstream DNS servers.
4. Set local DNS host records.
5. Deploy dnsmasq drop-in files (notify restart of `pihole-FTL`).
6. Create `/opt/infra` directory tree.
7. Deploy `Caddyfile`.
8. Configure autossh tunnel and systemd service.

### Wiki Planner Integration

The wiki planner (`_wiki_planner.py`) watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering regeneration of this page when any of those files are modified.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used for UEFI boot. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for booting PCs. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface. |
| **SSH** | Secure Shell —

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:25 AM EST.*
