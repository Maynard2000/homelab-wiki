# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` host (`192.168.1.2`) is the homelab's network gateway node. It runs four tightly-coupled services: **Pi-hole** for DNS and DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account.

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

Caddy runs in Docker and listens on `:80`. It routes traffic by hostname:

| Virtual Host | Proxied To | Notes |
|---|---|---|
| `:80` (default) | `host.docker.internal:8080` | Pi-hole admin dashboard |
| `pihole.home` | `host.docker.internal:8080` | Pi-hole admin dashboard |
| `jellyfin.home` | `192.168.1.10:8096` | Jellyfin media server |
| `immich.home` | `192.168.1.10:2283` | Immich photo service |
| `raphael.home` | `host.docker.internal:8090` | Raphael web runner (via autossh tunnel) |
| `wiki.home` | `192.168.1.116:8080` | Wiki service on orin-nano |
| `:8081` | `/srv/pxe` (file server) | PXE boot file browser |

The Caddyfile is deployed to `/opt/infra/caddy/Caddyfile` (mode `0644`, owned by `maynard`). Caddy's data and config directories live at `/opt/infra/caddy/data` and `/opt/infra/caddy/config`.

### autossh (SSH Tunnels)

A persistent SSH tunnel named `raphael-tunnel` forwards port **8090** from the Pi-hole box to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is why Caddy can reach `host.docker.internal:8090` — the tunnel terminates locally.

### PXE Boot (dnsmasq drop-ins)

Two `dnsmasq.d` config files extend Pi-hole's DHCP:

- **`02-pxe.conf`** — Enables TFTP serving from `/opt/infra/pxe`, matches BIOS/EFI client architectures, identifies Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) to exclude them from netboot.xyz, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` to other x86 machines.
- **`05-raphael-dns.conf`** — Adds a static DNS override: `address=/raphael.home/192.168.1.2`.

### Tailscale

Installed for mesh VPN access. Tailscale provides WireGuard-encrypted connectivity between the Pi-hole node and other homelab machines, enabling access from outside the LAN.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

Everything is driven by `pihole.yml`, an Ansible playbook targeting `hosts: pihole` with `become: true`. Secrets are loaded from `../vars/secrets.yml`.

1. **Package install** — `apt` installs autossh, Docker, docker-compose, and Tailscale.
2. **Pi-hole v6 config** — `pihole-FTL --config` sets upstream DNS, local host records, and enables `/etc/dnsmasq.d` loading.
3. **dnsmasq drop-ins** — Custom configs are copied to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart via handler.
4. **Directory structure** — `/opt/infra/`, `/opt/infra/caddy/`, `/opt/infra/caddy/data`, `/opt/infra/caddy/config`, `/opt/infra/pxe` are created, all owned by `maynard`.
5. **Caddyfile** — Deployed to `/opt/infra/caddy/Caddyfile`, triggering a Caddy reload.
6. **PXE files** — Alpine Linux netboot images are downloaded; `/opt/infra/pxe` is made world-readable (`o=rX`) so both `dnsmasq-tftp` and Caddy can serve it.

### Data Flow Diagram

```
Client on LAN
    │
    ▼ (DNS query)
Pi-hole (192.168.1.2:53)
    │  resolves *.home → 192.168.1.2
    ▼
Caddy (Docker, :80)
    │  routes by Host header
    ├──► Pi-hole UI    → host.docker.internal:8080
    ├──► Jellyfin      → 192.168.1.10:8096
    ├──► Immich        → 192.168.1.10:2283
    ├──► Raphael       → host.docker.internal:8090
    │                         │
    │                         ▼ (autossh tunnel)
    │                    ai-master (192.168.1.102):8090
    ├──► Wiki          → 192.168.1.116:8080 (orin-nano)
    └──► PXE files     → /srv/pxe (file_server on :8081)
```

### Key Ports Summary

| Port | Service | Protocol |
|---|---|---|
| 53 | Pi-hole DNS | UDP/TCP |
| 67 | DHCP | UDP |
| 69 | TFTP (PXE) | UDP |
| 80 | Caddy HTTP | TCP |
| 8081 | Caddy PXE file browser | TCP |
| 8090 | Raphael tunnel endpoint | TCP (localhost) |

The entire stack is idempotent — re-running the playbook converges the node to the declared state with no drift.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:37 UTC.*
