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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` record. A dedicated dnsmasq drop-in (`05-raphael-dns.conf`) adds an explicit `address=/raphael.home/192.168.1.2` entry for the Raphael service.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by hostname:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080` as a default.

### PXE Boot (dnsmasq Drop-ins)

The `02-pxe.conf` drop-in enables TFTP serving from `/opt/infra/pxe` and matches client architecture via DHCP option 77:

- **BIOS clients** (arch `0`) receive `netboot.xyz.kpxe`.
- **EFI x86_64 clients** (arch `7` or `9`) receive `netboot.xyz.efi`.
- **Raspberry Pi MACs** (prefixes `dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are excluded via `tag:!rpi` to prevent conflicts with Pi-specific boot protocols.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on `ai-master.home`. The tunnel runs under the `maynard` user account and is managed as a systemd service.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting the `pihole` host group with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook creates `/opt/infra/` and subdirectories (`/opt/infra/caddy`, `/opt/infra/caddy/data`) owned by the `maynard` user. The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` with mode `0644`.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole DNS | `53` | DNS |
| TFTP (PXE boot) | `69` | TFTP |
| Autossh tunnel | `8090` | SSH forward |

### Secrets

Sensitive values — basic auth credentials for `raphael.home` — are loaded from `../vars/secrets.yml` via `vars_files`. The playbook references `raphael_auth_user` and `raphael_auth_hash` in the Caddyfile template.

### Tailscale

Tailscale is installed on the Pi-hole node to provide encrypted mesh networking across the homelab. It enables secure access to services from remote locations without exposing ports to the internet. The autossh tunnel to ai-master rides over this Tailscale mesh, ensuring the Raphael web runner is reachable even when the homelab is not directly accessible.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices joining a network. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current PCs. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface on older PCs. |
| **MAC** | Media Access Control address — a unique hardware identifier burned into a network interface. |
| **SSH** | Secure

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:27 AM EST.*
