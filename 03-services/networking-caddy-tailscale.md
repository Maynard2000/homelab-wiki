# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack provides three core functions: **DNS resolution with ad-blocking** (Pi-hole), **reverse proxying** (Caddy), and **secure remote access** (Tailscale). All three run on the Pi-hole host (`192.168.1.2`), which acts as the network's front door — every device's DNS queries resolve through it, and every `.home` service routes through Caddy.

The architecture is layered:

- **Pi-hole** sits at the DNS layer, resolving local `.home` names to `192.168.1.2` and forwarding upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`). It also handles DHCP and PXE boot services via dnsmasq drop-ins.
- **Caddy** runs in Docker on the same host, listening on port `80`, and reverse-proxies requests to the correct backend service based on the `Host` header.
- **Tailscale** provides encrypted mesh networking for remote access. An **autossh** tunnel forwards port `8090` from the Pi-hole host to the Raphael web runner on the ai-master node.

This means a request to `http://raphael.home` flows: client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

## 2. Configuration & Components

### DNS & Hosts

Pi-hole v6 is configured via `pihole-FTL --config` commands in the Ansible playbook. Upstream DNS is set to Cloudflare resolvers. Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy handles the actual routing. A separate dnsmasq drop-in (`05-raphael-dns.conf`) adds an explicit `address=/raphael.home/192.168.1.2` override.

### dnsmasq Drop-ins

Two custom files deploy to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Enables TFTP and PXE boot. Matches BIOS and EFI x86_64 client architectures, serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from `192.168.1.2`. Raspberry Pi MAC prefixes are excluded from netboot.xyz to allow separate Pi boot handling.
- **`05-raphael-dns.conf`** — Explicit DNS override for `raphael.home`.

Pi-hole v6 requires `misc.etc_dnsmasq_d` set to `true` to load these drop-ins — the playbook enables this explicitly.

### Caddy Reverse Proxy

Caddy runs in Docker with its config at `/opt/infra/caddy/Caddyfile`. It routes traffic by hostname:

| Hostname | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `192.168.1.10:8096` | None |
| `immich.home` | `192.168.1.10:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `raphael.home` route is the only one protected with HTTP basic auth, using credentials from `secrets.yml` (`raphael_auth_user` / `raphael_auth_hash`).

### Autossh Tunnel

An autossh tunnel named `raphael-tunnel` forwards port `8090` from the Pi-hole host to the Raphael web runner on the ai-master node. This is why Caddy proxies `raphael.home` to `host.docker.internal:8090` — the tunnel terminates locally.

## 3. Deployment & Wiring

### Packages & Services

The `pihole.yml` Ansible playbook installs:

- `autossh` — persistent SSH tunnel management
- `docker.io` + `docker-compose` — Caddy container runtime
- `tailscale` — mesh VPN

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by the `maynard` user:

| Path | Purpose |
|---|---|
| `/opt/infra/caddy/` | Caddyfile and config |
| `/opt/infra/caddy/data/` | Caddy runtime data |
| `/opt/infra/caddy/config/` | Caddy persistent config |
| `/opt/infra/pxe/` | PXE boot files |

### Key Ports

| Service | Port | Role |
|---|---|---|
| Caddy (HTTP) | `80` | Reverse proxy entry |
| Autossh tunnel | `8090` | Raphael runner forward |
| Pi-hole DNS | `53` | DNS resolution |
| TFTP | `69` | PXE boot delivery |

### Playbook Flow

The `pihole.yml` playbook targets `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`. Key variables:

- `pihole_ip: 192.168.1.2`
- `family_apps_ip: 192.168.1.10` (Jellyfin, Immich)
- `ai_master_ip: 192.168.1.102`
- `tunnel_user: maynard`

The playbook is tracked by the wiki planner under the `pihole` slug, watching for changes to `pihole`, `caddy`, `tailscale`, and `profile_infra.yaml`.

### Tailscale Integration

Tailscale is installed on the Pi-hole host to provide mesh VPN access. This allows remote devices to reach `.home` services without exposing ports to the internet. The exact tailnet configuration is managed outside the playbook scope but the package installation ensures the client is available for manual or scripted join.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **DNS** | Domain Name System — translates human-readable names (like `pihole.home`) into IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining the network. |
| **PXE** | Preboot Execution Environment — allows machines to boot from the network instead of local storage. |
| **TFTP** | Trivial File Transfer Protocol — lightweight protocol used to deliver boot files during PXE. |
| **dnsmasq** | A lightweight DNS/DHCP server; Pi-hole uses it internally. Drop-in configs extend its behavior. |
| **Caddy** | A web server that acts as a reverse proxy, routing requests to different backends by hostname. |
| **Reverse Proxy** | A server that sits in front of backend services, forwarding client requests to the right one. |
| **Tailscale** | A mesh VPN that creates encrypted tunnels between devices, enabling remote access without port forwarding. |
| **autossh** | A tool that maintains a persistent SSH tunnel, automatically reconnecting if the connection drops. |
| **SSH Tunnel** | Encrypted forwarding of a network port

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:16 PM EST.*
