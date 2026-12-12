# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` node (`192.168.1.2`) is the homelab's network gateway and service front door. It runs four tightly-coupled services: **Pi-hole** for DNS/DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account with `become: true`.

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

All resolve to `192.168.1.2` so that Caddy — listening on port 80 — can route traffic to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs as a Docker container and serves as the HTTP front door. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

- **`:80` / `pihole.home`** → `host.docker.internal:8080` (the Pi-hole dashboard)
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server on `family_apps`)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo service on `family_apps`)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind basic auth)
- **`wiki.home`** → `192.168.1.116:8080` (wiki service)

The `raphael.home` route is protected by HTTP basic auth using credentials stored in `secrets.yml`.

### autossh (Persistent SSH Tunnels)

`autossh` maintains resilient SSH tunnels from the `pihole` node to remote AI nodes. The playbook defines a tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael Web Runner on `ai_master_ip` (`192.168.1.102`). This is how Caddy can reach `host.docker.internal:8090` — the tunnel terminates on the Pi-hole host itself.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based encrypted mesh networking, allowing devices outside the LAN to reach homelab services securely. It is installed via `apt` and configured separately.

### PXE Boot Server

The playbook also configures Pi-hole's DHCP to serve PXE boot files from `/opt/infra/pxe`. Two `dnsmasq.d` drop-ins are deployed:

- **`02-pxe.conf`** — DHCP match rules for BIOS and EFI x86_64 clients, Raspberry Pi MAC detection, TFTP root at `/opt/infra/pxe`, and `netboot.xyz` boot file delivery.
- **`05-raphael-dns.conf`** — Explicit `address=/raphael.home/192.168.1.2` override.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets the `pihole` host group with `become: true`.
2. **Packages** are installed via `apt` (autossh, docker.io, docker-compose, tailscale).
3. **Pi-hole v6** is configured via `pihole-FTL --config` CLI commands for upstreams and local DNS hosts. The `misc.etc_dnsmasq_d` flag is set to `true` so custom drop-ins load.
4. **dnsmasq drop-ins** are copied to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart via handler.
5. **Directory structure** under `/opt/infra/` is created (caddy, caddy/data, caddy/config, pxe) owned by `maynard`.
6. **Caddyfile** is deployed to `/opt/infra/caddy/Caddyfile` with the routing rules above.
7. **Caddy container** is launched via Docker Compose with config and data volumes mounted.

### Data Flow Diagram

```
Client Device
  → DNS query to 192.168.1.2 (Pi-hole)
  → Resolves *.home → 192.168.1.2
  → HTTP request hits Caddy :80
  → Caddy reverse-proxies to correct backend:
      • raphael.home → localhost:8090 (autossh tunnel → ai-master)
      • jellyfin.home → 192.168.1.10:8096
      • immich.home → 192.168.1.10:2283
      • wiki.home → 192.168.1.116:8080
      • pihole.home → localhost:8080 (Pi-hole dashboard)
```

### Key Ports

| Service | Port | Notes |
|---|---|---|
| Caddy (HTTP) | `80` | All `.home` traffic |
| Pi-hole dashboard | `8080` | Via `host.docker.internal` |
| Raphael tunnel | `8090` | autossh → `192.168.1.102` |
| Jellyfin | `8096` | On `192.168.1.10` |
| Immich | `2283` | On `192.168.1.10` |
| Wiki | `8080` | On `192.168.1.116` |
| TFTP (PXE) | `69` | `/opt/infra/pxe` root |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:28 AM EST.*
