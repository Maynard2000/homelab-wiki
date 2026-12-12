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

All resolve to `192.168.1.2` so that Caddy, listening on port 80, can route traffic to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs as a Docker container and serves as the HTTP front door. Its `Caddyfile` is deployed to `/opt/infra/caddy/Caddyfile` and defines routing rules:

| Domain | Proxied To | Notes |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | Dashboard |
| `jellyfin.home` | `192.168.1.10:8096` | Media server |
| `immich.home` | `192.168.1.10:2283` | Photo library |
| `raphael.home` | `host.docker.internal:8090` | Basic auth required |
| `wiki.home` | `192.168.1.116:8080` | Wiki service |

The `host.docker.internal` references point back to the Pi-hole host itself, meaning the Raphael web runner (port 8090) and the Pi-hole dashboard (port 8080) run directly on the node. The `raphael.home` route is protected with HTTP basic authentication using credentials stored in `secrets.yml`.

### autossh (Persistent SSH Tunnels)

The playbook defines an `autossh_tunnels` variable that creates a persistent SSH tunnel named `raphael-tunnel`. This tunnel forwards port `8090` from the Pi-hole node to the Raphael Web Runner on the `ai-master` node (`192.168.1.102`). The tunnel runs under the `maynard` user and automatically reconnects if dropped, ensuring Caddy always has a live backend to proxy to.

### Tailscale (Mesh VPN)

Tailscale provides a WireGuard-based mesh VPN overlay. It is installed via `apt` and gives remote devices secure access to the homelab without exposing ports to the internet. Each node joins the tailnet and can reach every other node by its Tailscale IP or hostname regardless of physical network location.

### PXE Boot Server

The playbook also configures Pi-hole's DHCP to serve PXE boot files. Two `dnsmasq.d` drop-in files are deployed:

- **`02-pxe.conf`** — Enables TFTP from `/opt/infra/pxe`, matches BIOS and EFI x86_64 clients, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` boot images. Raspberry Pi MAC addresses are explicitly excluded from PXE boot.
- **`05-raphael-dns.conf`** — Adds a static DNS address entry for `raphael.home` pointing to `192.168.1.2`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets the `pihole` host group with `become: true`.
2. **Packages** are installed via `apt` with a 1-hour cache validity.
3. **Pi-hole v6** is configured via `pihole-FTL --config` CLI calls for upstreams and local DNS hosts. The `misc.etc_dnsmasq_d` flag is set to `true` to enable loading of `/etc/dnsmasq.d/` drop-ins.
4. **dnsmasq drop-ins** are copied to `/etc/dnsmasq.d/` and trigger a `pihole-FTL` restart via a handler.
5. **Directory structure** under `/opt/infra/` is created with ownership set to `maynard`.
6. **Caddyfile** is deployed to `/opt/infra/caddy/Caddyfile` with mode `0644`.
7. **Caddy container** is launched via Docker Compose, mounting the config and data directories.

### Data Flow Diagram

```
Client Device
  → DNS query for *.home → Pi-hole (192.168.1.2:53)
  → Resolves to 192.168.1.2
  → HTTP request hits Caddy (:80)
  → Caddy reverse-proxies to correct backend:
      • raphael.home → localhost:8090 (via autossh tunnel → ai-master)
      • jellyfin.home → 192.168.1.10:8096
      • immich.home → 192.168.1.10:2283
      • wiki.home → 192.168.1.116:8080
      • pihole.home → localhost:8080
```

### Key Ports

- **53/UDP+TCP** — Pi-hole DNS resolver
- **67/UDP** — DHCP server
- **69/UDP** — TFTP for PXE boot
- **80/TCP** — Caddy HTTP reverse proxy
- **8080/TCP** — Pi-hole dashboard (local)
- **8090/TCP** — Raphael web runner (tunneled from `ai-master` at `192.168.1.102`)

### Secrets & Variables

Sensitive values (Raphael auth credentials, SSH keys) are loaded from `../vars/secrets.yml`. Infrastructure IPs are defined as playbook

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:48 PM EST.*
