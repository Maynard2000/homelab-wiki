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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the single ingress point. Upstream DNS is set to Cloudflare resolvers via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

### Caddy Reverse Proxy

Caddy runs in Docker with its config deployed to `/opt/infra/caddy/Caddyfile` (owned by user `maynard`). The routing table:

| Host Header | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by `basic_auth`, using credentials stored in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080`.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection from the Pi-hole host to ai-master, forwarding local port `8090` to the Raphael web runner. This is managed as a systemd service under the `maynard` user account.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS (`client-arch 0`) and EFI x86_64 (`client-arch 7,9`) clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac=set:rpi` tags.
- **`05-raphael-dns.conf`** — Adds a redundant DNS address entry for `raphael.home` → `192.168.1.2`.

Pi-hole v6 must have `misc.etc_dnsmasq_d` enabled to load these drop-ins:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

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

The playbook ensures the following layout under `/opt/infra`:

| Path | Owner | Purpose |
|---|---|---|
| `/opt/infra` | `maynard` | Root infra directory |
| `/opt/infra/caddy` | `maynard` | Caddyfile location |
| `/opt/infra/caddy/data` | `maynard` | Caddy data volume |
| `/opt/infra/caddy/config` | `maynard` | Caddy config volume |
| `/opt/infra/pxe` | `maynard` | PXE boot images |

### Secrets

Sensitive values (basic auth credentials, SSH keys) are loaded from `../vars/secrets.yml` via `vars_files`. These are never hardcoded in the playbook.

### Service Dependencies

Pi-hole-FTL restarts automatically when dnsmasq drop-in files change (via Ansible `notify: Restart pihole-FTL`). Caddy and autossh run as persistent services — Caddy in Docker, autossh as a systemd unit — ensuring the proxy and tunnel survive reboots.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — a protocol that lets a machine boot from the network instead of a local disk. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used by PXE to download boot images. |
| **EFI** | Extensible Firmware Interface — the modern replacement for BIOS; used by most current UEFI systems. |
| **BIOS** | Basic Input/Output System — the legacy firmware interface for older PCs. |
| **MAC** | Media Access Control address — a unique hardware identifier burned into a network interface. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access and tunneling. |
| **TLS** | Transport Layer Security — the cryptographic protocol behind HTTPS encryption. |
| **FT

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:27 AM EST.*
