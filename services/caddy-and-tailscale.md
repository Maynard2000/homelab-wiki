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

All resolve to `192.168.1.2` because Caddy sits on that same host and routes traffic to the correct backend by hostname.

### Caddy (Reverse Proxy)

Caddy runs as a Docker container listening on port `80`. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines hostname-based routing rules:

- **`pihole.home`** → `host.docker.internal:8080` (local llama-server or dashboard)
- **`jellyfin.home`** → `192.168.1.10:8096` (Jellyfin media server on `family_apps`)
- **`immich.home`** → `192.168.1.10:2283` (Immich photo service on `family_apps`)
- **`raphael.home`** → `host.docker.internal:8090` (Raphael web runner, behind `basic_auth`)
- **`wiki.home`** → `192.168.1.116:8080` (wiki service)

The `raphael.home` route is protected by HTTP Basic Auth using credentials from `secrets.yml`.

### autossh (Persistent Tunnels)

`autossh` maintains resilient SSH tunnels from the `pihole` node to remote AI nodes. The playbook defines one tunnel:

- **`raphael-tunnel`** — forwards local port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is how Caddy reaches `host.docker.internal:8090` for `raphael.home`.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based encrypted mesh networking, allowing remote access to all homelab services without exposing ports to the internet. It is installed via `apt` and joins the node to the tailnet.

### PXE Boot Server

The playbook also configures Pi-hole's built-in `dnsmasq` as a PXE/TFTP boot server for network booting new machines:

- TFTP root: `/opt/infra/pxe`
- Boot files: `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI x86_64)
- Raspberry Pi MAC addresses are excluded from PXE boot via `dhcp-mac` tag matching

---

## 3. How It's Wired Together

### Data Flow

```
Client → DNS query → Pi-hole (192.168.1.2:53)
       → resolves *.home → 192.168.1.2
       → HTTP request → Caddy (:80)
       → routes by Host header → backend service
```

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Pi-hole DNS | `53` | UDP/TCP |
| Caddy HTTP | `80` | TCP |
| autossh tunnel | `8090` | TCP (SSH) |
| TFTP (PXE) | `69` | UDP |

### Deployment Details

- **Playbook**: `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole`, `become: true`
- **Variables**: loaded from `../vars/secrets.yml` (auth hashes, tunnel credentials)
- **Key vars**: `pihole_ip: 192.168.1.2`, `family_apps_ip: 192.168.1.10`, `ai_master_ip: 192.168.1.102`, `tunnel_user: maynard`
- **dnsmasq drop-ins**: `02-pxe.conf` (PXE boot config), `05-raphael-dns.conf` (explicit `address=/raphael.home/192.168.1.2`)
- **Directory structure**: `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` owned by `maynard`
- **Pi-hole v6 config**: `misc.etc_dnsmasq_d` enabled to load `/etc/dnsmasq.d/` drop-ins; upstreams and hosts set via `pihole-FTL --config` CLI

### Related Nodes

| Node | IP | Role |
|---|---|---|
| `pihole` | `192.168.1.2` | DNS, proxy, PXE, VPN |
| `family_apps` | `192.168.1.10` | Jellyfin, Immich |
| `ai-master` | `192.168.1.102` | Raphael web runner |
| `agx-orin` | (inventory) | Qdrant, RAG, llama-server |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Pi-hole resolves all `.home` hostnames locally, eliminating external DNS dependency for the lab |
| **DHCP** | Dynamic Host Configuration Protocol | Pi-hole assigns IPs to devices joining the network; also tags devices for PXE boot decisions |
| **PXE** | Preboot Execution Environment | Allows bare-metal machines to boot over the network via TFTP, used for provisioning new nodes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:34 PM EST.*
