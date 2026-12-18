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

Each hostname also has a `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` entry.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`, deployed by the playbook. It listens on port `80` and routes by `Host` header:

| Hostname | Proxies To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `family-apps.home:8096` |
| `immich.home` | `family-apps.home:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `raphael.home` route is gated by HTTP basic auth using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients. Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe` on `192.168.1.2`.
- **`05-raphael-dns.conf`** — Pins `raphael.home` to `192.168.1.2` via `address=/` directive.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master. The tunnel runs under the `maynard` user account and is managed as a systemd service.

### Tailscale

Tailscale is installed via `apt` and provides encrypted WireGuard-based mesh networking across all homelab nodes, enabling access to services from outside the local network.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

**Key variables:**

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

**Task sequence:**

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable dnsmasq drop-ins** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — Copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`; notify handler restarts `pihole-FTL`.
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`.
6. **Deploy Caddyfile** — Written to `/opt/infra/caddy/Caddyfile` with mode `0644`.

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy HTTP | `80` | TCP |
| Pi-hole admin | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |
| Jellyfin (remote) | `8096` | TCP |
| Immich (remote) | `2283` | TCP |

### Directory Layout

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   └── data/
└── pxe/
    ├── netboot.xyz.kpxe
    └── netboot.xyz.efi
```

### Handlers

The playbook defines a handler to restart `pihole-FTL` when dnsmasq drop-in files change, ensuring DNS configuration takes effect without manual intervention.

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:36 AM EST.*
