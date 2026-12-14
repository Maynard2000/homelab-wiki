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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the single ingress point. A dnsmasq drop-in (`05-raphael-dns.conf`) reinforces the Raphael entry with `address=/raphael.home/192.168.1.2`.

Upstream DNS is set to Cloudflare resolvers via:

```
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6's legacy `/etc/dnsmasq.d` loading is explicitly enabled with `misc.etc_dnsmasq_d true`, allowing custom drop-in files to coexist with FTL-managed config.

### Caddy Reverse Proxy

Caddy runs in Docker with its config deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). The routing table:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also proxies to `host.docker.internal:8080`. The Raphael endpoint is the only route protected by HTTP basic auth, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot (dnsmasq Drop-in)

The `02-pxe.conf` drop-in enables TFTP serving from `/opt/infra/pxe` and matches client architectures:

- **BIOS** (`option:client-arch,0`) → `netboot.xyz.kpxe`
- **EFI x86_64** (`option:client-arch,7` or `9`) → `netboot.xyz.efi`

Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from netboot.xyz boot — they use their own boot flow.

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on `ai-master.home`. This allows Caddy to reach the runner via `host.docker.internal:8090` without exposing the port on the LAN.

### Directory Structure

The playbook ensures the following layout under `/opt/infra`:

| Path | Owner | Purpose |
|---|---|---|
| `/opt/infra` | `maynard` | Root infra directory |
| `/opt/infra/caddy` | `maynard` | Caddyfile location |
| `/opt/infra/caddy/data` | `maynard` | Caddy persistent data |
| `/opt/infra/caddy/config` | `maynard` | Caddy config store |
| `/opt/infra/pxe` | root | TFTP boot images |

## 3. Deployment & Wiring

### Packages

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Ansible Playbook

The entire stack is deployed by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

Secrets (basic auth credentials) are loaded from `../vars/secrets.yml`.

### Task Flow

1. **Install packages** — apt with cache refresh.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — Cloudflare resolvers via `pihole-FTL --config`.
4. **Set local DNS hosts** — all `.home` entries via `pihole-FTL --config`.
5. **Deploy dnsmasq drop-ins** — PXE and Raphael DNS configs to `/etc/dnsmasq.d/`; triggers `Restart pihole-FTL` handler on change.
6. **Create directory structure** — `/opt/infra` tree with correct ownership.
7. **Deploy Caddyfile** — written to `/opt/infra/caddy/Caddyfile`.

### Ports Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy HTTP | `80` | TCP |
| Pi-hole admin | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

### Tailscale Integration

Tailscale is installed and provides the encrypted mesh overlay. The autossh tunnel leverages this mesh to reach `ai-master.home` securely without public exposure.

## Learning Corner: Ac

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:48 AM EST.*
