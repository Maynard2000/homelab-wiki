# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers five core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`ai-master.home`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.
- **Kanban boards** — `kanban.home` and `kanban-dev.home` resolve through Pi-hole and are proxied via Caddy.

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

Each hostname also has a `.maynard-homelab.dev` alias (e.g., `pihole.maynard-homelab.dev`), providing a parallel DNS namespace for external or development access.

### Caddy Reverse Proxy

Caddy runs inside Docker and is configured via `/opt/infra/caddy/Caddyfile`. It listens on port `80` and routes by `Host` header:

| Domain | Backend | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `family-apps.home:8096` | None |
| `immich.home` | `family-apps.home:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one gated by HTTP basic auth, using credentials defined in `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`). All other services are open on the LAN.

### PXE Boot (dnsmasq Drop-ins)

Two dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Matches BIOS (`client-arch 0`) and EFI x86-64 (`client-arch 7, 9`) clients. Excludes Raspberry Pi MAC addresses (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from TFTP root `/opt/infra/pxe` on `192.168.1.2`.
- **`05-raphael-dns.conf`** — Adds an explicit `address=/raphael.home/192.168.1.2` entry as a redundant DNS binding.

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards local port `8090` through SSH to the Raphael web runner on ai-master. The tunnel user is `maynard`. This allows Caddy on the Pi-hole host to reach the Raphael service running on a remote machine without exposing it directly on the network.

### Installed Packages

The playbook installs four key packages via `apt`:

- `autossh` — persistent SSH tunnel management
- `docker.io` + `docker-compose` — container runtime for Caddy
- `tailscale` — mesh VPN for secure remote access

## 3. Deployment & Wiring

### Playbook Execution

The entire stack is provisioned by a single Ansible playbook: `pihole.yml`, targeting the `pihole` host group with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

### Directory Structure

The playbook creates under `/opt/infra/`:

| Path | Purpose |
|---|---|
| `/opt/infra/` | Root directory (owner: `maynard`) |
| `/opt/infra/caddy/` | Caddyfile and config |
| `/opt/infra/caddy/data/` | Caddy persistent data |
| `/opt/infra/pxe/` | TFTP root for netboot.xyz |

### Port Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy reverse proxy | `80` | HTTP |
| Pi-hole admin (FTL) | `8080` | HTTP |
| Raphael tunnel | `8090` | HTTP (SSH fwd) |
| TFTP (PXE) | `69` | UDP |

### Handlers

Changes to dnsmasq drop-in files trigger a `Restart pihole-FTL` handler, ensuring DNS configuration changes take effect immediately without a full reboot.

### Tailscale Integration

Tailscale is installed and provides the encrypted mesh overlay. Nodes on the tailnet can reach `.home` services regardless of physical network location. The autossh tunnel to ai-master operates over this mesh, keeping the Raphael runner's port `8090` inaccessible from the broader LAN while still reachable via Caddy.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `wiki.home`) into IP addresses. |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol — simple, connectionless file transfer used by PXE clients to download boot images. |
| **FTL** | Pi-hole's Fast Telemetry engine — the core DNS resolver and query log database inside Pi-hole. |
| **Caddy** | A web server that acts as a reverse proxy, routing requests to different backends based on the domain name. |
| **Reverse Proxy** | A server that sits in front of backend services, forwarding

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:44 AM EST.*
