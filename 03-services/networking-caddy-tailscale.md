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

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by `Host` header:

| Virtual Host | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). All other routes are open on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7, 9`) clients, and serves `netboot.xyz.kpxe` or `netboot.xyz.efi` respectively. Raspberry Pi MAC addresses (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are explicitly excluded via `tag:!rpi`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override.

### Autossh Tunnels

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on `ai-master.home`. This tunnel runs under the `maynard` user and is managed as a systemd service.

## 3. Deployment & Wiring

### Packages & Prerequisites

The `pihole.yml` playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates the following layout under `/opt/infra/`, owned by `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   └── data/
└── pxe/
```

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole FTL (DNS) | `53` | UDP/TCP |
| Autossh tunnel (Raphael) | `8090` | HTTP |
| TFTP (PXE boot) | `69` | UDP |

### Playbook Execution

The entire stack is provisioned by a single Ansible playbook:

```
ansible-playbook playbooks/pihole.yml
```

It targets `hosts: pihole`, runs with `become: true`, and loads secrets from `../vars/secrets.yml`. Key variables include `pihole_ip` (`192.168.1.2`), `family_apps_ip` (`family-apps.home`), `ai_master_ip` (`ai-master.home`), and `tunnel_user` (`maynard`).

The playbook is idempotent — Pi-hole config changes use `pihole-FTL --config` with `changed_when` guards, and dnsmasq drop-ins trigger a `Restart pihole-FTL` handler only on change.

### Tailscale

Tailscale is installed as a package and provides the encrypted mesh overlay that allows remote access to the homelab. It works in tandem with the autossh tunnel: Tailscale handles node-to-node connectivity, while autossh forwards specific application ports (like `8090` for Raphael) through that mesh.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot eXecution Environment — boot a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used for booting on UEFI systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for booting PCs. |
| **FTL** | FTLDNS — Pi-hole's DNS engine (Faster Than Light DNS), the core resolver

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:10 PM EST.*
