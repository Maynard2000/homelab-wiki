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

| Virtual Host | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.99:8080` |

The `raphael.home` route is protected with HTTP Basic Auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}`). The `host.docker.internal` references point to services running on the Pi-hole host itself—port `8080` for the Pi-hole dashboard and port `8090` for the Raphael web runner (reached via the autossh tunnel).

### autossh (Persistent SSH Tunnel)

The playbook defines one autossh tunnel:

- **`raphael-tunnel`** — an SSH tunnel forwarding local port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is what makes `raphael.home` reachable through Caddy.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based mesh VPN access to the homelab from outside the LAN. It is installed via `apt` but not further configured by this playbook (configuration is handled interactively or via a separate mechanism).

---

## 3. How It Is Deployed & Wired Together

### Directory Layout

The playbook creates the following structure under `/opt/infra/`, all owned by `maynard`:

- `/opt/infra/caddy/` — Caddyfile and compose file
- `/opt/infra/caddy/data/` — Caddy persistent data
- `/opt/infra/caddy/config/` — Caddy config
- `/opt/infra/pxe/` — PXE boot files (netboot.xyz)

### dnsmasq Drop-in Files

Two custom files are deployed to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — Configures PXE boot support. It matches BIOS and EFI x86_64 clients, identifies Raspberry Pi MACs, enables TFTP from `/opt/infra/pxe`, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` boot images from `192.168.1.2`.
- **`05-raphael-dns.conf`** — Adds an explicit dnsmasq address rule for `raphael.home` → `192.168.1.2` (belt-and-suspenders alongside the Pi-hole v6 hosts config).

### Data Flow

1. A client on the LAN queries `wiki.home` → Pi-hole resolves it to `192.168.1.2`.
2. The request hits Caddy on port `80`.
3. Caddy matches the `Host` header and reverse-proxies to `192.168.1.99:8080` (OtterWiki).
4. For `raphael.home`, Caddy first checks Basic Auth credentials, then proxies to `host.docker.internal:8090`, which is the autossh tunnel endpoint forwarding to `192.168.1.102:8090` on the ai-master node.

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:38 PM EST.*
