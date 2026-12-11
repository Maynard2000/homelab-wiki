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

Caddy runs in a Docker container and listens on port **80**. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

- **`:80` / `pihole.home`** → `host.docker.internal:8080` (local LLM inference)
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo service)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind HTTP Basic Auth)
- **`wiki.home`** → `192.168.1.116:8080` (wiki service)

The `host.docker.internal` references allow Caddy to reach services running directly on the Pi-hole host (outside Docker), while IP-based routes reach other LAN nodes.

### autossh (Persistent Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole node to the `ai-master` node (`192.168.1.102`). The playbook defines a tunnel named **raphael-tunnel** forwarding local port **8090**, which Caddy then proxies for `raphael.home`. This decouples the web runner from direct LAN exposure.

### Tailscale (Mesh VPN)

Tailscale provides a WireGuard-based mesh VPN overlay, enabling secure access to the homelab from anywhere without port-forwarding. It is installed via `apt` and integrates at the OS network layer.

### PXE Boot Server

The playbook also configures Pi-hole's DHCP to serve PXE boot files from `/opt/infra/pxe`. Two `dnsmasq.d` drop-ins are deployed:

- **`02-pxe.conf`** — DHCP match rules for BIOS and EFI x86_64 clients, Raspberry Pi MAC detection, TFTP root at `/opt/infra/pxe`, and `netboot.xyz` boot file delivery.
- **`05-raphael-dns.conf`** — Explicit `address=/raphael.home/192.168.1.2` override for DNS resolution.

---

## 3. How It's Wired Together

### Data Flow

1. A client on the LAN queries `wiki.home` → Pi-hole resolves to `192.168.1.2`.
2. The HTTP request hits Caddy on port 80.
3. Caddy matches the `Host` header and proxies to `192.168.1.116:8080`.
4. For `raphael.home`, Caddy enforces Basic Auth, then proxies to `host.docker.internal:8090` (the autossh tunnel endpoint).

### Key Ports

| Service | Port | Notes |
|---|---|---|
| Caddy (HTTP) | 80 | All `.home` traffic |
| autossh tunnel | 8090 | Raphael web runner |
| TFTP (PXE) | 69 | Boot file delivery |

### Deployment Details

- **Playbook**: `homelab-iac/playbooks/pihole.yml`
- **Vars file**: `../vars/secrets.yml` (contains `raphael_auth_user`, `raphael_auth_hash`)
- **Key variables**: `pihole_ip` (`192.168.1.2`), `family_apps_ip` (`192.168.1.10`), `ai_master_ip` (`192.168.1.102`), `tunnel_user` (`maynard`)
- **Directory structure**: `/opt/infra/caddy/` (config + data), `/opt/infra/pxe/` (boot files)
- **Pi-hole v6 config**: Enabled via `pihole-FTL --config misc.etc_dnsmasq_d true` to load `/etc/dnsmasq.d/` drop-ins
- **Dnsmasq changes** trigger a `Restart pihole-FTL` handler

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates `.home` hostnames to IPs; Pi-hole is the network's sole resolver |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IPs and delivers PXE boot info; configured in Pi-hole |
| **PXE** | Preboot Execution Environment | Network boot protocol; Pi-hole serves `netboot.xyz` files via TFTP |
| **TFTP** | Trivial File Transfer Protocol | Lightweight protocol used to deliver PXE boot images |
| **EFI** | Extensible Firmware Interface | Modern boot standard; matched in dnsmasq for UEFI clients |
| **BIOS** | Basic Input/Output System | Legacy boot standard; also matched for older hardware |
| **SSH** | Secure Shell | Encrypted remote access; autossh tunnels rely on it |
| **VPN** | Virtual Private Network | Secure remote access overlay; provided by Tailscale |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:46 AM EST.*
