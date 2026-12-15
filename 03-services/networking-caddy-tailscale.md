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

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the playbook. It defines six routing rules:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |
| `:80` (default) | `host.docker.internal:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). Caddy runs inside Docker, so `host.docker.internal` resolves to the Pi-hole host itself.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches client architecture (BIOS arch `0`, EFI x86_64 arch `7`/`9`), excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`), and serves `netboot.xyz.kpxe` or `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override.

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account.

## 3. Deployment & Wiring

### Packages & Prerequisites

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates under `/opt/infra/`, owned by `maynard`:

- `/opt/infra/caddy/` — Caddyfile and config
- `/opt/infra/caddy/data/` — Caddy runtime data
- `/opt/infra/pxe/` — TFTP boot images

### Playbook Execution

The entire stack is deployed via a single Ansible playbook:

```
ansible-playbook playbooks/pihole.yml
```

Key variables from `pihole.yml`:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

Secrets (basic auth credentials) are loaded from `../vars/secrets.yml`.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin/API | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin (remote) | `8096` | HTTP |
| Immich (remote) | `2283` | HTTP |
| TFTP (PXE) | `69` | TFTP |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler to apply DNS configuration immediately.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot eXecution Environment — boots a machine over the network using DHCP and TFTP, before any OS is installed. |
| **TFTP** | Trivial File Transfer Protocol — a minimal file-transfer protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by UEFI-mode machines. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface on older PCs. |
| **MAC** | Media Access Control address — a unique hardware identifier burned into a network interface. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **Tailscale** | A mesh VPN that creates encrypted peer-to-peer connections between devices without manual port forwarding. |
| **autossh** | A wrapper around SSH that automatically reconnects if the tunnel drops. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:43 AM EST.*
