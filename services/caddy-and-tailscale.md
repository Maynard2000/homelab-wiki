# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` host (`192.168.1.2`) is the homelab's network gateway node. It runs four tightly-coupled services: **Pi-hole** for DNS and DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account with `become: true`.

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

All resolve to the Pi-hole box itself because Caddy sits in front and reverse-proxies to the actual backend.

### Caddy (Reverse Proxy)

Caddy runs in Docker and listens on `:80`. It routes traffic by hostname to the correct backend:

| Virtual Host | Backend Target |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.99:8080` |

- **`host.docker.internal`** routes back to the host machine itself (the Pi-hole box).
- **`raphael.home`** is protected by HTTP Basic Auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`).
- **`wiki.home`** points to `192.168.1.99:8080`, the OtterWiki service running on the `orin-nano` node.

### autossh (Persistent SSH Tunnels)

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is how `raphael.home` reaches the AI orchestrator despite it running on a different machine.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based mesh networking, enabling secure access to the homelab from outside the LAN without port forwarding.

---

## 3. How It's Wired Together

### Directory Layout

The playbook creates this structure under `/opt/infra/`, all owned by `maynard`:

- `/opt/infra/caddy/` — Caddyfile and Docker compose
- `/opt/infra/caddy/data/` — Caddy TLS/state data
- `/opt/infra/caddy/config/` — Caddy configuration
- `/opt/infra/pxe/` — PXE boot files (netboot.xyz)

### dnsmasq Drop-ins

Two custom files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — PXE/TFTP boot support. Matches BIOS and EFI client architectures, serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from the Pi-hole IP. Includes Raspberry Pi MAC-address matching for special boot handling.
- **`05-raphael-dns.conf`** — Explicit `address=/raphael.home/192.168.1.2` override ensuring Raphael's hostname resolves locally.

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Traffic Flow

1. A device on the LAN queries `wiki.home` → Pi-hole resolves to `192.168.1.2`.
2. The request hits Caddy on port `80`.
3. Caddy matches the `Host` header and reverse-proxies to `192.168.1.99:8080` (OtterWiki on `orin-nano`).
4. For `raphael.home`, Caddy enforces Basic Auth, then proxies to `host.docker.internal:8090`, which is the autossh tunnel forwarding to `ai-master` (`192.168.1.102`).

### Playbook Execution Order

1. Install packages (`apt`)
2. Enable Pi-hole v6 `dnsmasq.d` loading
3. Set upstream DNS servers
4. Set local DNS host entries
5. Deploy dnsmasq drop-in files (triggers `pihole-FTL` restart via handler)
6. Create `/opt/infra` directory tree
7. Deploy Caddyfile to `/opt/infra/caddy/Caddyfile`
8. Configure autossh tunnels

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:26 AM EST.*
