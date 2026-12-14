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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the single ingress point. The playbook also enables Pi-hole v6's loading of `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`, allowing custom drop-in files to extend DNS and DHCP behaviour.

Upstream DNS is set to Cloudflare resolvers:

```yaml
pihole_upstreams:
  - "1.1.1.1"
  - "1.0.0.1"
```

### Caddy Reverse Proxy

Caddy runs in Docker with its configuration deployed to `/opt/infra/caddy/Caddyfile`. The routing table:

| Host Header | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080` as a fallback.

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through Tailscale to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account and is managed as a systemd service. Tailscale provides the encrypted transport layer, so the SSH tunnel only needs to traverse the mesh — no port forwarding on the router.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot service:
- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Excludes Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) via `dhcp-mac=set:rpi`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe`.
- Enables TFTP with `enable-tftp` and logs DHCP activity.

**`05-raphael-dns.conf`** — Additional DNS override:
- `address=/raphael.home/192.168.1.2` — ensures Raphael resolves correctly even if the Pi-hole host list is bypassed.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

Secrets are loaded from `../vars/secrets.yml` (basic auth credentials).

### Package Installation

The playbook installs four packages via `apt`:

- `autossh` — SSH tunnel with automatic reconnection
- `docker.io` — Docker engine for Caddy
- `docker-compose` — Container orchestration
- `tailscale` — Mesh VPN

### Directory Structure

The playbook creates the following layout under `/opt/infra/`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   ├── data/
│   └── config/
└── pxe/
```

All directories are owned by `maynard:maynard` with mode `0755`. The `Caddyfile` is deployed with mode `0644`.

### Task Flow

1. **Install packages** — `apt` with cache refresh (3600s TTL).
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare IPs.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts` with all `.home` entries.
5. **Deploy dnsmasq drop-ins** — Copy `02-pxe.conf` and `05-raphael-dns.conf`; notify handler restarts `pihole-FTL`.
6. **Create directory structure** — `/opt/infra/` tree for Caddy and PXE.
7. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (ingress) | `80` | HTTP |
|

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:35 AM EST.*
