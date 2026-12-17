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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` record.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by hostname:

| Virtual Host | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080` as a default.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`), and serves `netboot.xyz.kpxe` / `netboot.xyz.efi`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `tag:!rpi`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override, ensuring the Raphael hostname resolves correctly even if Pi-hole's built-in DNS cache is stale.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH forward from port `8090` on the Pi-hole host to the Raphael web runner on ai-master. The tunnel runs under the `maynard` user account and is managed as a systemd service.

### Installed Packages

The playbook installs four packages on the Pi-hole host:

- `autossh` — persistent SSH tunnel management
- `docker.io` + `docker-compose` — Caddy container runtime
- `tailscale` — mesh VPN for remote access

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. It loads secrets from `../vars/secrets.yml` and defines all variables inline:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `family-apps.home`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`

Key task sequence:

1. **Install packages** — apt installs autossh, docker, tailscale.
2. **Enable dnsmasq drop-ins** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`.
4. **Deploy dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`.
6. **Deploy Caddyfile** — writes the full reverse proxy config to `/opt/infra/caddy/Caddyfile`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin / FTL | `8080` | HTTP |
| Raphael tunnel (autossh) | `8090` | SSH fwd |
| Jellyfin (family-apps) | `8096` | HTTP |
| Immich (family-apps) | `2283` | HTTP |
| TFTP (PXE boot) | `69` | TFTP |

### Tailscale Integration

Tailscale is installed on the Pi-hole host and provides encrypted mesh networking across the homelab. This allows remote access to Caddy-proxied services without exposing ports on the router. The autossh tunnel to ai-master rides over this mesh or standard SSH, depending on network topology.

### Wiki Planner Watch

The wiki planner (`_wiki_planner.py`) monitors this page for changes to `pihole`, `caddy`, `tailscale`, and `profile_inf

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:23 PM EST.*
