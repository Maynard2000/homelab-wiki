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

Each `.home` name also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus `telemetry.maynard-homelab.dev`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the playbook and owned by the `maynard` user. It defines six routing rules:

| Hostname | Proxies To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |
| `:80` (catch-all) | `host.docker.internal:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### PXE Boot Drop-in

The file `/etc/dnsmasq.d/02-pxe.conf` configures TFTP-based network booting:

- **BIOS clients** (arch `0`) receive `netboot.xyz.kpxe`.
- **EFI x86_64 clients** (arch `7` and `9`) receive `netboot.xyz.efi`.
- **Raspberry Pi MACs** (prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `tag:!rpi`.
- TFTP root is `/opt/infra/pxe`.

A second drop-in, `05-raphael-dns.conf`, adds an explicit `address=/raphael.home/192.168.1.2` entry for redundancy.

### Autossh Tunnel

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael web runner on `ai-master.home`. This runs under the `maynard` user account.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. It loads secrets from `../vars/secrets.yml`.

**Key variables:**

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

**Package installation:** The playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale` via apt.

**Task sequence:**

1. Enable Pi-hole v6 dnsmasq drop-in loading via `pihole-FTL --config misc.etc_dnsmasq_d true`.
2. Set upstream DNS servers to `["1.1.1.1", "1.0.0.1"]` via `pihole-FTL --config dns.upstreams`.
3. Deploy dnsmasq drop-in files (`02-pxe.conf`, `05-raphael-dns.conf`) to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart on change.
4. Create the `/opt/infra` directory tree (`caddy/`, `caddy/data/`) owned by `maynard`.
5. Deploy the Caddyfile to `/opt/infra/caddy/Caddyfile`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Caddy reverse proxy | `80` | HTTP |
| Pi-hole admin UI | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin (family-apps) | `8096` | HTTP |
| Immich (family-apps) | `2283` | HTTP |
| Wiki (192.168.1.116) | `8080` | HTTP |
| TFTP (PXE boot) | `69` | TFTP |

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

### Tailscale Integration

Tailscale is installed on the Pi-hole host and provides the encrypted mesh overlay. The autossh tunnel to `ai-master.home` relies on Tailscale routing for connectivity, ensuring the Raphael web runner is reachable from the Pi-hole node without exposing SSH to the LAN.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:29 PM EST.*
