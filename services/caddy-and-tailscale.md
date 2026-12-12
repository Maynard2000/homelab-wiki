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

All resolve to `192.168.1.2` because Caddy listens on that host and routes by `Host:` header.

### Caddy (Reverse Proxy)

Caddy runs in a Docker container and serves as the HTTP front door. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

- **`:80` (default)** → `host.docker.internal:8080` (local LLM server)
- **`pihole.home`** → `host.docker.internal:8080`
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo server)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind basic auth)
- **`wiki.home`** → `192.168.1.116:8080` (wiki service)

The `raphael.home` route is protected with HTTP basic auth (`raphael_auth_user` / `raphael_auth_hash` from secrets).

### autossh (Persistent Tunnels)

`autossh` maintains resilient SSH tunnels from the `pihole` node to remote AI nodes. The playbook defines one tunnel:

- **`raphael-tunnel`** — SSH tunnel to the Raphael Web Runner on `ai-master` (`192.168.1.102`), forwarding local port `8090`. This is what Caddy proxies `raphael.home` to via `host.docker.internal:8090`.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking, allowing any device on the tailnet to reach homelab services without exposing them to the internet. It's installed via `apt` and managed independently of the other services.

### PXE Boot Server

The playbook also configures Pi-hole's DHCP to serve PXE boot files from `/opt/infra/pxe/`. Two `dnsmasq.d` drop-ins are deployed:

- **`02-pxe.conf`** — DHCP matching for BIOS and EFI x86_64 clients, TFTP root at `/opt/infra/pxe`, serving `netboot.xyz.kpxe` and `netboot.xyz.efi`. Raspberry Pi MAC addresses are excluded via `dhcp-mac` sets.
- **`05-raphael-dns.conf`** — Explicit `address=/raphael.home/192.168.1.2` override for DNS resolution.

---

## 3. How It's Wired Together

### Data Flow

```
Client → DNS query → Pi-hole (192.168.1.2)
       → resolves .home → 192.168.1.2
       → HTTP request → Caddy (port 80)
       → routed by Host: header to backend
```

### Key Ports

| Service | Port | Notes |
|---|---|---|
| Caddy HTTP | `80` | All `.home` traffic |
| autossh tunnel | `8090` | Raphael web runner |
| Jellyfin | `8096` | On `192.168.1.10` |
| Immich | `2283` | On `192.168.1.10` |
| Wiki | `8080` | On `192.168.1.116` |
| TFTP (PXE) | `69` | Boot files |

### Directory Structure

- `/opt/infra/caddy/` — Caddyfile, data, and config (owned by `maynard`)
- `/opt/infra/pxe/` — PXE boot images
- `/etc/dnsmasq.d/` — Custom DNS/DHCP drop-ins

### Deployment

Everything is provisioned idempotently via `pihole.yml`. The playbook uses `pihole-FTL --config` for Pi-hole v6 settings, `ansible.builtin.copy` for drop-in files and Caddyfile, and `ansible.builtin.file` for directory creation. A handler restarts `pihole-FTL` when dnsmasq configs change.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates `.home` hostnames to IPs; Pi-hole is the resolver |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IPs and serves PXE boot options |
| **PXE** | Preboot Execution Environment | Network boot protocol; Pi-hole serves boot files via TFTP |
| **TFTP** | Trivial File Transfer Protocol | Lightweight protocol used to deliver PXE boot images |
| **IaC** | Infrastructure as Code | The entire setup is declarative Ansible playbooks |
| **VPN** | Virtual Private Network | Tailscale provides encrypted mesh access |
| **SSH** | Secure Shell | autossh tunnels ride over SSH to reach remote nodes |
| **FTL** | Fast Telemetry Layer | Pi-hole v6's DNS engine (`pihole-FTL`) |
| **EFI** | Extensible Firmware Interface |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:17 AM EST.*
