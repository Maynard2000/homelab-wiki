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

Caddy runs as a Docker container and serves as the homelab's HTTP reverse proxy. Its `Caddyfile` is deployed to `/opt/infra/caddy/Caddyfile` and defines routing rules:

| Domain | Proxied To | Notes |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | Pi-hole admin dashboard |
| `jellyfin.home` | `192.168.1.10:8096` | Media server |
| `immich.home` | `192.168.1.10:2283` | Photo library |
| `raphael.home` | `host.docker.internal:8090` | Basic auth required |
| `wiki.home` | `192.168.1.99:8080` | OtterWiki instance |

The `host.docker.internal` references point back to the host itself, reaching services that run directly on the Pi-hole node or are tunneled in via autossh.

### autossh (Persistent Tunnels)

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This makes the Raphael service accessible locally at `host.docker.internal:8090`, which Caddy then proxies under `raphael.home` with basic-auth protection.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking, allowing remote access to the homelab without port forwarding. It is installed via `apt` and joins the node to the tailnet.

### PXE Boot Server

The playbook also configures Pi-hole's DHCP to serve PXE boot files from `/opt/infra/pxe`. A `dnsmasq.d` drop-in (`02-pxe.conf`) matches BIOS and EFI x86_64 clients (excluding Raspberry Pi MACs) and directs them to `netboot.xyz.kpxe` or `netboot.xyz.efi` served from the Pi-hole IP.

---

## 3. How It's Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets the `pihole` host group with `become: true`.
2. **Packages** are installed via `apt` (autossh, docker.io, docker-compose, tailscale).
3. **Pi-hole v6** is configured via `pihole-FTL --config` CLI calls — upstreams, local DNS hosts, and enabling `/etc/dnsmasq.d` loading.
4. **dnsmasq drop-ins** are deployed to `/etc/dnsmasq.d/` (PXE config, Raphael DNS override), triggering a `pihole-FTL` restart via handler.
5. **Directory structure** under `/opt/infra/` is created (caddy, caddy/data, caddy/config, pxe) owned by `maynard`.
6. **Caddyfile** is written to `/opt/infra/caddy/Caddyfile` with all reverse-proxy rules.
7. **Caddy container** is launched via Docker Compose with config and data volumes mounted.
8. **autossh** tunnel is established to `ai-master` (`192.168.1.102`) forwarding port 8090.

### Data Flow Diagram

```
Client → Pi-hole DNS → resolves *.home → 192.168.1.2
Client → Caddy :80 → routes by hostname:
  pihole.home   → host:8080 (Pi-hole dashboard)
  jellyfin.home → 192.168.1.10:8096
  immich.home   → 192.168.1.10:2283
  raphael.home  → host:8090 (autossh tunnel → ai-master)
  wiki.home     → 192.168.1.99:8080 (OtterWiki)
```

### Key Ports

- **80** — Caddy HTTP listener (all `.home` traffic)
- **8080** — Pi-hole admin dashboard (host-local)
- **8090** — Raphael Web Runner (tunneled from `192.168.1.102`)
- **53** — Pi-hole DNS (FTL)
- **67/68** — DHCP (Pi-hole)
- **69** — TFTP (PXE boot files from `/opt/infra/pxe`)

### Variables & Secrets

The playbook loads `../vars/secrets.yml` for sensitive values including `raphael_auth_user` and `raphael_auth_hash` (used in Caddy's basic-auth block for `raphael.home`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:15 PM EST.*
