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

All resolve to `192.168.1.2` because Caddy sits on that same host and routes traffic to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs in a Docker container listening on port `80`. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

- **`:80` / `pihole.home`** → `host.docker.internal:8080` (the Pi-hole dashboard or local LLM server)
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server on the family-apps node)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo backup)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind HTTP Basic Auth)
- **`wiki.home`** → `192.168.1.116:8080` (wiki service on a separate node)

The `host.docker.internal` references allow the container to reach services running directly on the host.

### autossh (Persistent SSH Tunnels)

The playbook defines an `autossh_tunnels` variable that creates a persistent SSH tunnel named `raphael-tunnel` forwarding port `8090` to the Raphael Web Runner on the `ai-master` node (`192.168.1.102`). This tunnel keeps a resilient connection alive so Caddy can reach the runner even if it resides behind NAT or on a different network segment.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based encrypted mesh networking. It allows remote access to the homelab without port-forwarding on the router, and it lets nodes reach each other via stable Tailscale IPs regardless of local network changes.

### PXE Boot Server (dnsmasq Drop-in)

The `02-pxe.conf` dnsmasq drop-in configures PXE boot support:

- Matches BIOS and UEFI x86_64 clients via `dhcp-match`
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`)
- Enables TFTP from `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- The `05-raphael-dns.conf` drop-in adds an explicit `address=/raphael.home/192.168.1.2` entry

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets `hosts: pihole` with `become: true`
2. Loads secrets from `../vars/secrets.yml` (e.g., `raphael_auth_user`, `raphael_auth_hash`)
3. Installs packages, configures Pi-hole v6 via CLI, deploys dnsmasq drop-ins
4. Creates directory structure under `/opt/infra/` owned by `maynard`
5. Deploys the `Caddyfile` and Docker Compose stack for Caddy
6. Sets up autossh tunnel configuration

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Data Flow

```
Client Device
  → DNS query to 192.168.1.2 (Pi-hole)
  → Resolves raphael.home → 192.168.1.2
  → HTTP request hits Caddy :80
  → Caddy routes to host.docker.internal:8090
  → autossh tunnel → ai-master (192.168.1.102)
  → Raphael Web Runner responds
```

### Port Map

- **80** — Caddy reverse proxy (all `.home` traffic)
- **8090** — Raphael Web Runner (via autossh tunnel)
- **8096** — Jellyfin (on `192.168.1.10`)
- **2283** — Immich (on `192.168.1.10`)
- **8080** — Wiki (on `192.168.1.116`) or local LLM

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. Pi-hole serves as the network's DNS resolver. |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses to devices joining the network. Pi-hole also handles DHCP here. |
| **PXE** | Preboot Execution Environment | Allows

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:02 AM EST.*
