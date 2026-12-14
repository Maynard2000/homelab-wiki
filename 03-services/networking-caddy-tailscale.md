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
| `kanban-dev.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy on that host handles reverse-proxying to the real backend. Upstream DNS is set to Cloudflare via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6's loading of `/etc/dnsmasq.d` is enabled with:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via `/opt/infra/caddy/Caddyfile`. Each `Host` header routes to a distinct backend:

| Virtual Host | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`). The catch-all `:80` block also proxies to `host.docker.internal:8080`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account and is managed as a systemd service.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7,9`) clients. Excludes Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Installed Packages

The playbook installs: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra` exists with subdirectories:

- `/opt/infra/caddy` — Caddyfile and config
- `/opt/infra/caddy/data` — Caddy persistent data
- `/opt/infra/pxe` — TFTP boot images

All owned by `maynard:maynard` with mode `0755`.

### Secrets

Sensitive values (`raphael_auth_user`, `raphael_auth_hash`) are loaded from `../vars/secrets.yml` via `vars_files`.

### Service Restart

Changes to dnsmasq drop-in files trigger a handler that restarts `pihole-FTL`, ensuring DNS and PXE configs take effect immediately.

### Wiki Planner Watch

The wiki planner monitors changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml` to keep this documentation in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — modern replacement for BIOS; used for UEFI boot on x86-64 systems. |
| **BIOS** | Basic Input/Output System — legacy firmware interface for PC boot. |
| **MAC** | Media Access Control — a unique hardware address assigned to a network interface. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and tunneling. |
| **TLS** | Transport Layer Security — cryptographic protocol that encrypts network traffic (used by Caddy for HTTPS). |
| **FTL** | FTLDNS — Pi-hole's DNS engine daemon (`pihole-FTL`). |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server; Pi-hole v6 uses it under the hood. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:31 PM EST.*
