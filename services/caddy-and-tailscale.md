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

### autossh (Persistent SSH Tunnels)

The playbook defines an `autossh_tunnels` variable that creates a persistent SSH tunnel named `raphael-tunnel`. This tunnel forwards local port `8090` on the Pi-hole host to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. Caddy then proxies `raphael.home` to `host.docker.internal:8090`, which reaches the tunnel endpoint.

### Tailscale (Mesh VPN)

Tailscale is installed as a package and provides WireGuard-based mesh networking, allowing remote access to the homelab without exposing ports to the internet.

### PXE Boot Support (dnsmasq drop-in)

The file `02-pxe.conf` configures DHCP options for network booting:

- **Architecture matching:** Detects BIOS (`client-arch 0`), EFI x86_64 (`client-arch 7, 9`).
- **Raspberry Pi exclusion:** MAC address patterns (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) are tagged as `rpi` and excluded from netboot.xyz boot.
- **TFTP:** Enabled with root at `/opt/infra/pxe`, serving a "Raspberry Pi Boot" prompt.
- **Boot files:** Non-RPi BIOS clients get `netboot.xyz.kpxe`; non-RPi EFI clients get `netboot.xyz.efi`, both served from `192.168.1.2`.

The file `05-raphael-dns.conf` adds a redundant dnsmasq-level DNS override: `address=/raphael.home/192.168.1.2`.

---

## 3. How It Is Deployed & Wired Together

### Playbook Structure

The entire setup is driven by `homelab-iac/playbooks/pihole.yml`:

```
hosts: pihole
become: true
vars_files: ../vars/secrets.yml
```

Secrets (e.g., `raphael_auth_user`, `raphael_auth_hash`) are pulled from a separate `secrets.yml` file, keeping credentials out of the main playbook.

### Task Flow

| # | Task | Mechanism |
|---|---|---|
| 1 | Install packages | `apt` with `autossh`, `docker.io`, `docker-compose`, `tailscale` |
| 2 | Enable dnsmasq.d loading | `pihole-FTL --config misc.etc_dnsmasq_d true` |
| 3 | Set upstream DNS | `pihole-FTL --config dns.upstreams` → `["1.1.1.1","1.0.0.1"]` |
| 4 | Set local DNS hosts | `pihole-FTL --config dns.hosts` → five `.home` entries |
| 5 | Deploy dnsmasq drop-ins | `ansible.builtin.copy` to `/etc/dnsmasq.d/` → notifies `Restart pihole-FTL` |
| 6 | Create directory structure | `/opt/infra`, `/opt/infra/caddy/{data,config}`, `/opt/infra/pxe` |
| 7 | Deploy Caddyfile | Written to `/opt/infra/caddy/Caddyfile` → notifies `Reload Caddy` |

### Data Flow Diagram

```
Client Device
    │
    ▼  DNS query for *.home
Pi-hole (192.168.1.2:53)
    │  resolves all .home → 192.168.1.2
    ▼
Caddy (192.168.1.2:80)
    │  routes by Host header
    ├── pihole.home ──► host.docker.internal:8080 (Pi-hole admin)
    ├── jellyfin.home ──► 192.168.1.10:8096
    ├── immich.home ──► 192.168.1.10:2283
    ├── raphael.home ──► host.docker.internal:8090
    │                         │
    │                         ▼  autossh tunnel
    │                    ai-master (192.168.1.102)
    ├── wiki.home ──► 192.168.1.116:8080 (orin-nano)
    └── :8081 ──► /srv/pxe (file browse)
```

### Key Ports Summary

| Port | Service | Bound On |
|---|---|---|
| `53` | Pi-hole DNS | `192.168.1.2` |
| `80` | Caddy HTTP | `192.168.1.2` |
| `8080` | Pi-hole admin | `localhost` (via Docker) |
| `8081` | Caddy PXE file server | `192.168.1.2` |
| `8090` | autossh tunnel → Raphael | `localhost` (via SSH forward) |
| `69` | TFTP (PXE) | `192.168.1.2` |

### Handlers

Two handlers ensure services pick up config changes:

- **Restart pihole-FTL** — triggered by dnsmasq drop-in file changes.
- **Reload Caddy** — triggered by Caddyfile changes.

This playbook is idempotent: re-running it converges the host to the declared state without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:20 UTC.*
