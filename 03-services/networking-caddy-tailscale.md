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

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy. Upstream DNS is set to Cloudflare resolvers via:

```bash
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
```

Pi-hole v6 also requires explicit enablement of `/etc/dnsmasq.d` drop-in loading:

```bash
pihole-FTL --config misc.etc_dnsmasq_d true
```

### Caddy Reverse Proxy

Caddy runs inside Docker with its configuration deployed to `/opt/infra/caddy/Caddyfile`. The routing table:

| Hostname | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials defined in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). The catch-all `:80` block also proxies to `host.docker.internal:8080`.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq configuration files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches client architecture (BIOS arch `0`, EFI x86_64 arch `7`/`9`) and serves `netboot.xyz.kpxe` or `netboot.xyz.efi` from TFTP root `/opt/infra/pxe`. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are explicitly excluded via `dhcp-mac` tag matching.
- **`05-raphael-dns.conf`** — Adds a redundant `address=/raphael.home/192.168.1.2` entry at the dnsmasq level.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH forward from the Pi-hole host to ai-master, exposing port `8090` locally. The tunnel runs under the `maynard` user account.

## 3. Deployment & Wiring

### Packages & Prerequisites

The `pihole.yml` playbook installs four packages on the Pi-hole host:

- `autossh` — persistent SSH tunnel daemon
- `docker.io` + `docker-compose` — Caddy container runtime
- `tailscale` — mesh VPN client

### Directory Structure

The playbook creates the following layout under `/opt/infra/`, owned by `maynard`:

```
/opt/infra/
├── caddy/
│   ├── Caddyfile
│   ├── data/
│   └── config/
└── pxe/
```

### Playbook Execution

The entire stack is provisioned via a single [Ansible](/glossary#ansible) playbook:

```bash
ansible-playbook playbooks/pihole.yml
```

Key variables sourced from `secrets.yml`:

| Variable | Purpose |
|---|---|
| `tunnel_user` | SSH user for autossh (`maynard`) |
| `raphael_auth_user` | Basic auth username |
| `raphael_auth_hash` | Basic auth password hash |
| `family_apps_ip` | Resolves to `family-apps.home` |
| `ai_master_ip` | Resolves to `ai-master.home` |

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Caddy (reverse proxy) | `80` | HTTP |
| Pi-hole admin UI | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP |
| Jellyfin (remote) | `8096` | HTTP |
| Immich (remote) | `2283` | HTTP |
| TFTP (PXE) | `69` | TFTP |
| DNS | `53` | UDP/TCP |

### Service Dependencies

Pi-hole must be running before Caddy can route traffic. The autossh tunnel must be established before `raphael.home` is reachable. Tailscale must be connected for any cross-network access. The dnsmasq drop-ins are loaded automatically when `pihole-FTL` restarts — the playbook notifies a handler to trigger this after deploying new configs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — a minimal file-transfer protocol used by PXE clients to download boot images. |
| **FTL** | Pi-hole's core engine (FTL stands for "Faster than Light") — handles DNS filtering, query logging, and configuration. |
| **Caddy** | A web server that doubles

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:19 PM EST.*
