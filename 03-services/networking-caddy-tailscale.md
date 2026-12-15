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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` record.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the playbook, owned by the `maynard` tunnel user. It defines six routing rules:

| Hostname | Backend | Notes |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | Pi-hole admin UI |
| `jellyfin.home` | `family-apps.home:8096` | Media server |
| `immich.home` | `family-apps.home:2283` | Photo backup |
| `raphael.home` | `host.docker.internal:8090` | Basic auth required |
| `wiki.home` | `192.168.1.116:8080` | Wiki service |
| `:80` (default) | `host.docker.internal:8080` | Catch-all |

The `raphael.home` route is the only one protected by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — Matches client architecture via DHCP option 12 (client-arch `0` = BIOS, `7`/`9` = EFI x86_64). Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from PXE boot. Non-RPi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) from TFTP root `/opt/infra/pxe`.

**`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` dnsmasq record as a redundant DNS path.

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` through Tailscale to the Raphael web runner on `ai-master.home`. The tunnel runs as user `maynard` and is the bridge between Caddy's Docker container (via `host.docker.internal`) and the remote runner.

## 3. Deployment & Wiring

### Packages & Prerequisites

The `pihole.yml` playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`. Docker and docker-compose support the Caddy container; autossh maintains the tunnel; tailscale provides mesh networking.

### Playbook Execution Order

The `pihole.yml` playbook (targeting `hosts: pihole`, `become: true`) executes in this sequence:

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq drop-in loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams` with Cloudflare IPs.
4. **Deploy dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf`; notifies handler to restart `pihole-FTL`.
5. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` owned by `maynard`.
6. **Deploy Caddyfile** — Writes `/opt/infra/caddy/Caddyfile` with all reverse proxy rules.
7. **Set up autossh tunnel** — Configures systemd service for the `raphael-tunnel` on port `8090`.

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Caddy (HTTP) | `80` | TCP |
| Pi-hole admin UI | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| Jellyfin (remote) | `8096` | TCP |
| Immich (remote) | `2283` | TCP |
| TFTP (PXE) | `69` | UDP |

### Variables & Secrets

The playbook loads `../vars/secrets.yml` for sensitive values. Key variables include `pihole_ip` (`192.168.1.2`), `family_apps_ip` (`family-apps.home`), `ai_master_ip` (`ai-master.home`), `tunnel_user` (`maynard`), and the `pihole_hosts` list containing all DNS entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot eXecution Environment — boots a machine over the network instead of from a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:27 AM EST.*
