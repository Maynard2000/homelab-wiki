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

All resolve to the Pi-hole box itself, where Caddy then routes traffic to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs as a Docker container and listens on port `80`. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

- **`:80` (default)** → `host.docker.internal:8080` (local llama-server)
- **`pihole.home`** → `host.docker.internal:8080`
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo service)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind basic auth)
- **`wiki.home`** → `192.168.1.116:8080` (wiki service)

The `raphael.home` route is protected with HTTP basic auth using credentials from `secrets.yml`.

### autossh (Persistent Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole node to remote AI machines. The playbook defines a tunnel named `raphael-tunnel` that forwards local port `8090` to the Raphael Web Runner on the `ai-master` node (`192.168.1.102`). This is how Caddy reaches the Raphael service running on a different host.

### Tailscale (Mesh VPN)

Tailscale provides a WireGuard-based mesh VPN overlay, giving every registered node a stable private IP reachable from anywhere. This enables secure access to homelab services without exposing ports to the public internet.

### PXE Boot Server

The playbook also configures dnsmasq drop-ins (`02-pxe.conf`) to enable TFTP-based network booting. It serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI x86_64) images from `/opt/infra/pxe/`, with special handling for Raspberry Pi MAC addresses.

---

## 3. How It's Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets the `pihole` host group with `become: true`.
2. **Packages** are installed via `apt` (autossh, docker.io, docker-compose, tailscale).
3. **Pi-hole v6** is configured via `pihole-FTL --config` CLI commands — upstreams, local hosts, and enabling `/etc/dnsmasq.d` loading.
4. **dnsmasq drop-ins** are copied to `/etc/dnsmasq.d/` (PXE config, Raphael DNS override), triggering a `pihole-FTL` restart via handler.
5. **Directory structure** under `/opt/infra/` is created (caddy, caddy/data, caddy/config, pxe).
6. **Caddyfile** is deployed to `/opt/infra/caddy/Caddyfile` owned by `maynard`.

### Traffic Flow

```
Client → Pi-hole DNS (resolves .home → 192.168.1.2)
       → Caddy :80 (routes by hostname)
       → Backend service (local or remote via autossh tunnel)
```

### Key Ports

| Service | Port | Notes |
|---|---|---|
| Caddy | `80` | HTTP entry point |
| autossh tunnel | `8090` | Raphael web runner |
| TFTP (PXE) | `69` | Boot images |
| Pi-hole FTL | `53` | DNS resolution |

### Data Persistence

- Caddy config: `/opt/infra/caddy/Caddyfile`
- Caddy data/config: `/opt/infra/caddy/data/`, `/opt/infra/caddy/config/`
- PXE boot files: `/opt/infra/pxe/`
- dnsmasq configs: `/etc/dnsmasq.d/`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. Pi-hole handles this for the entire lab. |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses to devices joining the network. Pi-hole also serves this role. |
| **PXE** | Preboot Execution Environment | Allows machines to boot from the network without a local OS — used here with netboot.xyz for bare-metal provisioning. |
| **TFTP** | Trivial File Transfer Protocol | Simple file transfer used by PXE clients to download boot images. Enabled via dnsmasq. |
| **VPN** | Virtual Private Network | Creates encrypted tunnels over untrusted networks. Tailscale provides this as a mesh overlay. |
| **SSH** | Secure Shell | Encrypted remote login protocol. autossh keeps SSH tunnels alive for service routing. |
| **UEFI** | Unified Extensible Firmware Interface | Modern replacement for BIOS; the playbook serves separate boot files for UEFI clients. |
| **TTL** | Time To Live | In DNS, controls how long a record is cached. In networking, prevents packets from looping

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:01 AM EST.*
