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

All resolve to the Pi-hole box itself, where Caddy listens on port 80 and routes traffic to the correct backend.

### PXE Boot Server

A `dnsmasq.d` drop-in (`02-pxe.conf`) enables TFTP serving from `/opt/infra/pxe` and configures DHCP boot options for BIOS and EFI x86_64 clients via `netboot.xyz`. Raspberry Pi MAC address ranges are matched separately for Pi-specific boot handling.

### Caddy (Reverse Proxy)

Caddy runs in Docker and routes HTTP traffic based on hostname. Its `Caddyfile` is deployed to `/opt/infra/caddy/Caddyfile` owned by `maynard`.

**Routing rules:**

| Hostname | Backend |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.99:8080` |

`raphael.home` is protected with HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`).

### autossh (SSH Tunnels)

An autossh tunnel named `raphael-tunnel` maintains a persistent SSH connection forwarding port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is what Caddy proxies `raphael.home` to via `host.docker.internal:8090`.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking, allowing remote access to all homelab services without port forwarding.

---

## 3. How It's Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets the `pihole` host with `become: true`.
2. **Packages** are installed via `apt` (autossh, docker.io, docker-compose, tailscale).
3. **Pi-hole v6** is configured via CLI: `pihole-FTL --config` sets upstreams, local hosts, and enables `/etc/dnsmasq.d` loading.
4. **dnsmasq drop-ins** are copied to `/etc/dnsmasq.d/` — a handler restarts `pihole-FTL` on change.
5. **Directory structure** under `/opt/infra/` is created (caddy, caddy/data, caddy/config, pxe) owned by `maynard`.
6. **Caddyfile** is deployed to `/opt/infra/caddy/Caddyfile`.
7. **Caddy container** is started via Docker Compose with config/data volumes mounted.

### Data Flow Diagram

```
Client Device
  → DNS query to 192.168.1.2 (Pi-hole)
  → Resolves *.home → 192.168.1.2
  → HTTP request hits Caddy :80
  → Caddy routes to backend:
      • raphael.home → localhost:8090 (autossh tunnel → ai-master)
      • jellyfin.home → 192.168.1.10:8096
      • immich.home → 192.168.1.10:2283
      • wiki.home → 192.168.1.99:8080
      • pihole.home → localhost:8080
```

### Key Ports

- **53** — Pi-hole DNS (TCP/UDP)
- **67/68** — DHCP
- **69** — TFTP (PXE boot)
- **80** — Caddy HTTP reverse proxy
- **8090** — autossh tunnel endpoint (Raphael Web UI)

### Node Profile Confirmation

From `profile_infra.yaml`, the `pihole` node shows:

- **Roles defined & detected:** dns-sinkhole, reverse-proxy, pxe-boot-server
- **Services defined:** `pihole-FTL` (port listed in profile)
- **Drift:** none — all defined services match detected state
- **Docker:** enabled (required for Caddy container)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:56 PM EST.*
