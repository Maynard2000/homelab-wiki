# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` node (`192.168.1.2`) is the homelab's network gateway. It runs four tightly-coupled services: **Pi-hole** for DNS/DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account with `become: true`.

Per `profile_infra.yaml`, the node carries three defined roles: **dns-sinkhole**, **reverse-proxy**, and **pxe-boot-server** — all confirmed as detected with zero drift.

---

## 1. What Is Installed & Configured

The playbook installs these packages via `apt`:

| Package | Purpose |
|---|---|
| `autossh` | Persistent SSH tunnel daemon |
| `docker.io` | Container runtime |
| `docker-compose` | Multi-container orchestration |
| `tailscale` | WireGuard-based mesh VPN |

Pi-hole v6 is already present on the host. The playbook configures it through the `pihole-FTL --config` CLI and deploys custom `dnsmasq.d` drop-in files. Caddy runs as a Docker container with its config and data persisted under `/opt/infra/caddy/`.

---

## 2. What Each Service Does

### Pi-hole (DNS + DHCP)

Pi-hole acts as the network's DNS resolver and DHCP server. It forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`) and resolves local `.home` hostnames to `192.168.1.2` so that Caddy can intercept them.

**Local DNS entries** (configured via `pihole-FTL --config dns.hosts`):

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

All resolve to the Pi-hole box itself, where Caddy picks up the request and proxies it to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs in Docker and listens on port `80`. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) routes traffic by hostname:

- **`pihole.home`** → `host.docker.internal:8080` (Pi-hole admin dashboard)
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo backup)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind basic auth)
- **`wiki.home`** → `192.168.1.99:8080` (OtterWiki)

The `raphael.home` route is protected with HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from secrets).

### autossh (Persistent Tunnels)

autossh maintains a resilient SSH tunnel from the Pi-hole node to the AI master (`192.168.1.102`). The defined tunnel:

- **`raphael-tunnel`** — forwards local port `8090` to the Raphael Web Runner on `ai-master`, making it reachable via Caddy's `host.docker.internal:8090` route.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based encrypted mesh networking, allowing remote access to the homelab without exposing ports to the internet.

### PXE Boot Server

The playbook also deploys a TFTP-based PXE boot service rooted at `/opt/infra/pxe`. A `dnsmasq.d` drop-in (`02-pxe.conf`) handles DHCP matching for BIOS and EFI x86_64 clients, serving `netboot.xyz.kpxe` and `netboot.xyz.efi` boot images. Raspberry Pi MAC addresses are matched separately for Pi-specific boot flows.

---

## 3. How It's Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets the `pihole` host group with `become: true`.
2. **Packages** are installed via `apt` (autossh, docker.io, docker-compose, tailscale).
3. **Pi-hole v6** is configured via CLI: `misc.etc_dnsmasq_d true` enables dnsmasq drop-in loading, then upstream DNS and local host entries are set.
4. **dnsmasq drop-ins** are copied to `/etc/dnsmasq.d/` (`02-pxe.conf`, `05-raphael-dns.conf`), triggering a `pihole-FTL` restart via handler.
5. **Directory structure** under `/opt/infra/` is created (caddy, caddy/data, caddy/config, pxe) owned by `maynard`.
6. **Caddyfile** is deployed to `/opt/infra/caddy/Caddyfile` with hostname-based reverse proxy rules.
7. **autossh tunnel** is established to `ai-master` (`192.168.1.102`) on port `8090`.

### Key Ports & Data Flow

| Service | Port | Backend Target |
|---|---|---|
| Caddy (HTTP) | `80` | Routes by hostname |
| Pi-hole FTL | `53` | Upstream: `1.1.1.1`, `1.0.0.1` |
| autossh tunnel | `8090` | `ai-master` (`192.168.1.102`) |
| TFTP (PXE) | `69` | `/opt/infra/pxe` |

### Request Path Example

A browser hits `wiki.home` → Pi-hole resolves to `192.168.1.2` → Caddy on port `80` matches the hostname → proxies to `192.168.1.99:8080` (OtterWiki). For `raphael.home`, the same flow applies but traffic passes through basic auth before reaching the autossh tunnel on port `8090`, which forwards to the Raphael Web Runner on `ai-master`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:03 AM EST.*
