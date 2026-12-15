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

Each `.home` entry also has a corresponding `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), plus a `telemetry.maynard-homelab.dev` record — all pointing to `192.168.1.2`.

### Caddy Reverse Proxy

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` by the `pihole.yml` playbook. It defines host-based routing rules:

| Virtual Host | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic authentication (`basic_auth` with credentials from `secrets.yml`). All other routes are open on the LAN. Caddy runs as a Docker container with its data directory at `/opt/infra/caddy/data`, owned by the `maynard` user.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Classifies DHCP clients by architecture tag (`bios` = arch 0, `efi-x86_64` = arch 7/9), excludes known Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`), and serves `netboot.xyz.kpxe` or `netboot.xyz.efi` via TFTP rooted at `/opt/infra/pxe`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` override, ensuring the Raphael hostname resolves even if Pi-hole's built-in DNS cache is stale.

### Autossh Tunnel

A systemd-managed autossh tunnel named `raphael-tunnel` forwards local port `8090` through Tailscale to the Raphael web runner on `ai-master.home`. The tunnel user is `maynard`. This allows Caddy (running on the Pi-hole host) to reach the Raphael service via `host.docker.internal:8090` without exposing it directly on the LAN.

## 3. Deployment & Wiring

### Ansible Playbook: `pihole.yml`

The entire stack is provisioned by a single playbook targeting the `pihole` host group with `become: true`.

**Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

**Task sequence:**

1. Enable Pi-hole v6 dnsmasq drop-in loading via `pihole-FTL --config`.
2. Set upstream DNS to `["1.1.1.1", "1.0.0.1"]`.
3. Deploy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`.
4. Create `/opt/infra/caddy/` directory structure (owned by `maynard`).
5. Deploy the Caddyfile to `/opt/infra/caddy/Caddyfile`.
6. Set up the autossh tunnel for port `8090`.

Secrets (basic auth credentials, SSH keys) are loaded from `../vars/secrets.yml`.

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy HTTP | `80` | TCP |
| Pi-hole admin UI | `8080` | TCP |
| Raphael tunnel | `8090` | TCP |
| Jellyfin (remote) | `8096` | TCP |
| Immich (remote) | `2283` | TCP |
| TFTP (PXE) | `69` | UDP |

### Tailscale Integration

Tailscale is installed as a system package and provides the mesh network overlay. The autossh tunnel rides on top of Tailscale connectivity to reach `ai-master.home` securely. Other homelab nodes (e.g., `maynard-Z170N-Gaming-5`, `agx-orin`) are also on the Tailscale mesh, enabling cross-node service discovery without port forwarding.

### Monitoring & Wiki Integration

The `_wiki_planner.py` tool watches for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`, triggering wiki page regeneration when any of these components are modified — keeping documentation in sync with infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **DNS** | Domain Name System — translates hostnames to IP addresses. |
| **PXE** | Preboot Execution Environment — boots machines over the network. |
| **TFTP**

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:18 PM EST.*
