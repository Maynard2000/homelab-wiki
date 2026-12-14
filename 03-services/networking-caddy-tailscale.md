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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the single ingress point. A dnsmasq drop-in (`05-raphael-dns.conf`) reinforces `raphael.home` resolution at the dnsmasq level.

Upstream DNS is set to Cloudflare resolvers via:

```
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled with `misc.etc_dnsmasq_d true`, allowing custom drop-in files to take effect.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). It defines host-based routing:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `:80` catch-all block also proxies to `host.docker.internal:8080` (Pi-hole admin). Only `raphael.home` requires authentication — credentials are injected from `secrets.yml` as `raphael_auth_user` and `raphael_auth_hash`.

Caddy runs in Docker with persistent data and config directories at `/opt/infra/caddy/data` and `/opt/infra/caddy/config`.

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on `ai-master.home`. This allows Caddy to reach the runner via `host.docker.internal:8090` without exposing the runner directly on the LAN.

### PXE Boot (dnsmasq)

The `02-pxe.conf` drop-in configures TFTP-based network booting:

- **BIOS clients** (arch `0`) receive `netboot.xyz.kpxe`.
- **EFI x86_64 clients** (arch `7`, `9`) receive `netboot.xyz.efi`.
- **Raspberry Pi MACs** (prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `tag:!rpi`.

TFTP root is `/opt/infra/pxe`. DHCP logging is enabled for troubleshooting.

## 3. Deployment & Wiring

### Packages & Services

The playbook installs four key packages on the Pi-hole host:

| Package | Purpose |
|---|---|
| `autossh` | Persistent SSH tunnel to ai-master |
| `docker.io` | Container runtime for Caddy |
| `docker-compose` | Orchestration for Caddy container |
| `tailscale` | Mesh VPN for remote access |

### Directory Structure

All infrastructure artifacts live under `/opt/infra`, owned by user `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   ├── data/
│   └── config/
└── pxe/
```

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `family-apps.home`
- `ai_master_ip`: `ai-master.home`
- `tunnel_user`: `maynard`

Secrets (auth hashes, SSH keys) are loaded from `../vars/secrets.yml`. The playbook is idempotent — Pi-hole config commands use `check_mode: false` and conditional `changed_when` to avoid unnecessary restarts. dnsmasq drop-in changes trigger a `Restart pihole-FTL` handler.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy HTTP | `80` | TCP |
| Pi-hole Admin | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| TFTP (PXE) | `69` | UDP |

### Tailscale Integration

Tailscale is installed but configured at the mesh level (not in this playbook alone). It provides the encrypted overlay that allows `ai-master.home` to be reached via SSH for the autossh tunnel, even when the Pi-hole host is accessed remotely.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows a machine to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — a simple, connectionless protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS;

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:44 AM EST.*
