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

Each `.home` name also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` entry — all pointing to `192.168.1.2`.

### Caddy Reverse Proxy

Caddy runs in Docker and is configured via a `Caddyfile` deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). It listens on port `80` and routes by hostname:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The bare `:80` catch-all also proxies to `host.docker.internal:8080`.

### Autossh Tunnels

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael web runner on ai-master. This is managed as a systemd service under user `maynard`, ensuring the tunnel survives reboots and network interruptions.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients, and serves `netboot.xyz.kpxe` or `netboot.xyz.efi` respectively. Raspberry Pi MAC addresses (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `tag:!rpi`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry as a redundant DNS mapping.

## 3. Deployment & Wiring

### Ansible Playbook

The entire stack is provisioned by `pihole.yml`, targeting `hosts: pihole` with `become: true`. Key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `family-apps.home` |
| `ai_master_ip` | `ai-master.home` |
| `tunnel_user` | `maynard` |

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Directory Structure

The playbook ensures `/opt/infra/` exists with subdirectories for `caddy`, `caddy/data`, and `pxe`, all owned by `maynard`.

### Service Management

- **Pi-hole FTL** — Restarted via handler when dnsmasq drop-ins change.
- **Caddy** — Runs as a Docker container, managed via `docker-compose`.
- **Autossh** — Runs as a systemd service under `maynard`.
- **Tailscale** — Installed and available for mesh VPN; the node joins the tailnet on first run.

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole FTL (DNS) | `53` | UDP/TCP |
| Autossh tunnel (Raphael) | `8090` | HTTP |
| TFTP (PXE boot) | `69` | UDP |

### Playbook Execution

Run via:

```bash
ansible-playbook -i ~/homelab-iac/inventory.json \
  ~/homelab-iac/playbooks/pihole.yml
```

The playbook is idempotent — `pihole-FTL --config` commands use `check_mode: false` with `changed_when` guards, and file copies use `ansible.builtin.copy` which only triggers changes on content diff.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — allows machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — a lightweight protocol used by PXE clients to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern successor to BIOS; used by UEFI-booted systems. |
| **BIOS** | Basic Input/

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:26 AM EST.*
