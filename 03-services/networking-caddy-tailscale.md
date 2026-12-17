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

Each `.home` name also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` entry — all resolving to `192.168.1.2`.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). It listens on port `80` and routes by hostname:

| Virtual Host | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`). The bare `:80` catch-all also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot logic:
- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) via `dhcp-mac=set:rpi`.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) from `192.168.1.2`.

**`05-raphael-dns.conf`** — Explicit DNS override:
- `address=/raphael.home/192.168.1.2` — ensures Raphael resolves correctly even if Pi-hole's built-in DNS cache is stale.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection from the Pi-hole node to ai-master, forwarding local port `8090` to the Raphael web runner. This is managed as a systemd service under user `maynard`.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The entire stack is provisioned by a single Ansible playbook targeting the `pihole` host group with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Key tasks in order:**

1. Enable Pi-hole v6 dnsmasq drop-in loading via `pihole-FTL --config misc.etc_dnsmasq_d true`.
2. Set upstream DNS to `["1.1.1.1", "1.0.0.1"]` via `pihole-FTL --config dns.upstreams`.
3. Deploy dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`) — triggers `Restart pihole-FTL` handler on change.
4. Create directory structure under `/opt/infra/` (owned by `maynard`): `/opt/infra/caddy`, `/opt/infra/caddy/data`, and supporting paths.
5. Deploy `Caddyfile` to `/opt/infra/caddy/Caddyfile` with mode `0644`.
6. Configure autossh tunnel for port `8090` to ai-master.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin | `8080` | HTTP |
| Raphael tunnel | `8090` | SSH fwd |
| Jellyfin (family-apps) | `8096` | HTTP |
| Immich (family-apps) | `2283` | HTTP |
| Wiki (192.168.1.116) | `8080` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Secrets & Variables

Sensitive values (`raphael_auth_user`, `raphael_auth_hash`) are loaded from `../vars/secrets.yml`. Infrastructure variables (`pihole_ip`, `family_apps_ip`, `ai_master_ip`, `tunnel_user`) are defined at the top of the playbook.

### Tailscale

Tailscale is installed via the playbook and provides mesh VPN access to the Pi-hole node from anywhere. Combined with the autossh tunnel, this enables remote access to Raphael and all proxied services without exposing ports to the internet.

## Learning Corner: Acronyms (TLAs) & Key

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:59 PM EST.*
