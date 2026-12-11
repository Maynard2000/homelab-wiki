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

All resolve to `192.168.1.2` so traffic lands on Caddy, which then routes each hostname to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs as a Docker container listening on port `80`. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

- **`pihole.home`** → `host.docker.internal:8080` (local LLM server)
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo server)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind basic auth)
- **`wiki.home`** → `192.168.1.116:8080` (wiki service)

The `raphael.home` route is protected with HTTP basic auth (`{{ raphael_auth_user }}` / `{{ raphael_auth_hash }}` from `secrets.yml`).

### autossh (Persistent Tunnels)

`autossh` maintains resilient SSH tunnels from the `pihole` node to remote AI nodes. The playbook defines one tunnel:

- **`raphael-tunnel`**: SSH tunnel to the Raphael Web Runner on `ai-master` (`192.168.1.102`), forwarding local port `8090`. This is how Caddy reaches the Raphael service running on a different host.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking, allowing any node to reach any other node securely without exposing ports to the LAN. It's installed via `apt` and integrates with the node's existing network identity.

### PXE Boot Server (dnsmasq Drop-in)

The playbook also configures Pi-hole's DHCP to serve PXE boot files from `/opt/infra/pxe`. Two `dnsmasq.d` drop-in files are deployed:

- **`02-pxe.conf`**: Enables TFTP, matches BIOS/EFI client architectures, identifies Raspberry Pi MAC prefixes, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` boot images.
- **`05-raphael-dns.conf`**: Adds an explicit `address=/raphael.home/192.168.1.2` dnsmasq rule as a belt-and-suspenders DNS entry.

---

## 3. How It's Wired Together

### Deployment Flow

1. **Ansible playbook** (`pihole.yml`) targets the `pihole` host group with `become: true`.
2. **Packages** are installed via `apt` (autossh, docker.io, docker-compose, tailscale).
3. **Pi-hole v6** is configured via `pihole-FTL --config` CLI commands for upstreams and local DNS hosts. The `misc.etc_dnsmasq_d` flag is enabled so custom drop-ins in `/etc/dnsmasq.d/` are loaded.
4. **dnsmasq drop-ins** are copied to `/etc/dnsmasq.d/`, triggering a `pihole-FTL` restart via handler.
5. **Directory structure** under `/opt/infra/` is created (caddy, caddy/data, caddy/config, pxe) owned by `maynard`.
6. **Caddyfile** is deployed to `/opt/infra/caddy/Caddyfile` with routing rules.
7. **Caddy container** is started via Docker Compose with config/data volumes mounted.

### Traffic Flow

```
Client → Pi-hole DNS (resolves *.home → 192.168.1.2)
       → Caddy :80 (routes by hostname)
           → raphael.home → :8090 → autossh tunnel → ai-master (192.168.1.102)
           → wiki.home → 192.168.1.116:8080
           → jellyfin.home → 192.168.1.10:8096
           → immich.home → 192.168.1.10:2283
           → pihole.home → host.docker.internal:8080
```

### Key Ports

| Service | Port | Notes |
|---|---|---|
| Caddy | `80` | HTTP front door |
| autossh tunnel | `8090` | Raphael web runner |
| TFTP (PXE) | `69` | Boot file serving |
| Pi-hole FTL | `53` | DNS resolution |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates hostnames to IPs; Pi-hole is the network's DNS resolver |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IPs to devices; Pi-hole also serves DHCP with PXE extensions |
| **PXE** | Preboot Execution Environment | Network boot protocol; the `02-pxe.conf` drop-in enables booting machines over the network |
| **TFTP** | Trivial File Transfer

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:51 PM EST.*
