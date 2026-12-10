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

### Caddy (Reverse Proxy)

Caddy runs as a Docker container and serves as the homelab's HTTP ingress point. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

| Virtual Host | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.99:8080` |

The `host.docker.internal` references point back to services running on the Pi-hole host itself (or reachable via the Docker bridge). The `raphael.home` route is protected with HTTP basic authentication.

### autossh (Persistent Tunnels)

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This tunnel keeps a persistent SSH connection open so that Caddy can reach Raphael's web interface locally via `host.docker.internal:8090`.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking, allowing remote access to the homelab without exposing ports to the internet. It is installed via `apt` and configured out-of-band.

---

## 3. How It's Wired Together

### PXE Boot Server

The playbook also configures Pi-hole's DHCP to serve PXE boot files from `/opt/infra/pxe`. Two `dnsmasq.d` drop-ins are deployed:

- **`02-pxe.conf`** — DHCP matches for BIOS and EFI x86_64 clients, Raspberry Pi MAC address detection, TFTP root at `/opt/infra/pxe`, and `netboot.xyz` boot files served to non-Pi clients.
- **`05-raphael-dns.conf`** — Additional DNS address rule pinning `raphael.home` to `192.168.1.2`.

### Directory Structure

All infrastructure files live under `/opt/infra/`, owned by `maynard`:

- `/opt/infra/caddy/` — Caddyfile, data, and config directories
- `/opt/infra/pxe/` — PXE boot artifacts (Alpine Linux netboot images)

### Data Flow Summary

1. Client requests `jellyfin.home` → Pi-hole resolves to `192.168.1.2`
2. Request hits Caddy on port 80 → proxied to `192.168.1.10:8096`
3. Client requests `raphael.home` → Pi-hole resolves to `192.168.1.2`
4. Request hits Caddy → basic auth challenge → proxied to `host.docker.internal:8090` (autossh tunnel → `192.168.1.102`)
5. Client requests `wiki.home` → Pi-hole resolves to `192.168.1.2`
6. Request hits Caddy → proxied to `192.168.1.99:8080` (OtterWiki)

### Key Variables (from playbook)

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:38 AM EST.*
