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

Caddy runs as a Docker container and serves as the HTTP front door. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

- **`:80` (catch-all)** → `host.docker.internal:8080` (local LLM inference)
- **`pihole.home`** → `host.docker.internal:8080`
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo backup)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind basic auth)
- **`wiki.home`** → `192.168.1.116:8080` (wiki service)

The `raphael.home` route is protected by HTTP basic auth using credentials from `secrets.yml`.

### autossh (Persistent Tunnels)

`autossh` maintains resilient SSH tunnels from the `pihole` node to remote AI nodes. The playbook defines one tunnel:

- **`raphael-tunnel`**: SSH tunnel to the Raphael Web Runner on `ai-master` (`192.168.1.102`), forwarding local port `8090`. This is what Caddy proxies `raphael.home` to via `host.docker.internal:8090`.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking, allowing secure access to all homelab nodes from anywhere without port forwarding. It is installed via `apt` and integrates at the OS level.

### PXE Boot Server

The playbook also configures Pi-hole's embedded dnsmasq as a PXE boot server for network booting. Drop-in file `02-pxe.conf` enables TFTP from `/opt/infra/pxe` and serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI x86_64) to non-Raspberry-Pi clients. Raspberry Pi MAC addresses are matched separately for Pi-specific boot handling.

---

## 3. How It's Wired Together

### Data Flow

```
Client Browser
  → DNS query for *.home → Pi-hole (192.168.1.2) resolves to 192.168.1.2
  → HTTP request hits Caddy on port 80
  → Caddy routes to correct backend:
      raphael.home → localhost:8090 (autossh tunnel → ai-master:8090)
      jellyfin.home → 192.168.1.10:8096
      immich.home → 192.168.1.10:2283
      wiki.home → 192.168.1.116:8080
      :80 catch-all → localhost:8080 (local llama-server)
```

### Key Ports

| Service | Port | Notes |
|---|---|---|
| Caddy HTTP | 80 | All `.home` traffic |
| autossh tunnel | 8090 | Raphael web runner |
| llama-server | 8080 | Local inference (catch-all) |
| TFTP (PXE) | 69 | Boot files |

### Deployment Details

- **Playbook**: `homelab-iac/playbooks/pihole.yml`
- **Vars**: `secrets.yml` (auth hashes), inline vars for IPs and DNS config
- **Directory structure**: `/opt/infra/caddy/` (config + data), `/opt/infra/pxe/` (boot files)
- **dnsmasq drop-ins**: `/etc/dnsmasq.d/02-pxe.conf`, `/etc/dnsmasq.d/05-raphael-dns.conf`
- **Pi-hole v6 config**: Enabled via `pihole-FTL --config misc.etc_dnsmasq_d true` to load custom dnsmasq files

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Pi-hole resolves `.home` hostnames to local IPs |
| **DHCP** | Dynamic Host Configuration Protocol | Pi-hole assigns IPs and serves PXE boot info |
| **PXE** | Preboot Execution Environment | Enables network booting via TFTP from `/opt/infra/pxe` |
| **TFTP** | Trivial File Transfer Protocol | Lightweight protocol used to serve PXE boot files |
| **UEFI** | Unified Extensible Firmware Interface | Modern boot standard; `netboot.xyz.efi` serves UEFI clients |
| **BIOS** | Basic Input/Output System | Legacy boot standard; `netboot.xyz.kpxe` serves BIOS clients |
| **SSH** | Secure Shell | autossh tunnels encrypted traffic to remote AI nodes |
| **VPN** | Virtual Private Network | Tailscale provides secure remote access to the lab |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:30 AM EST.*
