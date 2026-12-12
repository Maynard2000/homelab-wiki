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

All resolve to `192.168.1.2` because Caddy listens on that host and routes traffic to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs as a Docker container and serves as the HTTP front door. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines these routing rules:

| Domain | Proxied To | Auth |
|---|---|---|
| `pihole.home` | `host.docker.internal:8080` | None |
| `jellyfin.home` | `192.168.1.10:8096` | None |
| `immich.home` | `192.168.1.10:2283` | None |
| `raphael.home` | `host.docker.internal:8090` | Basic auth |
| `wiki.home` | `192.168.1.116:8080` | None |

The `host.docker.internal` references point back to the Pi-hole host itself, where `autossh` tunnels forward traffic to remote services.

### autossh (Persistent SSH Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole node to remote AI nodes. The playbook defines one tunnel:

- **raphael-tunnel**: Forwards local port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is how `raphael.home` traffic reaches the AI inference backend.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking, allowing secure access to the homelab from anywhere without port forwarding. It's installed but configured separately from the playbook's core tasks.

---

## 3. How It's Deployed & Wired Together

### PXE Boot Server

The playbook also configures Pi-hole's DHCP to serve PXE boot files from `/opt/infra/pxe`:

- **dnsmasq drop-in** (`02-pxe.conf`): Matches BIOS and EFI x86_64 clients, serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from `192.168.1.2`.
- **Raspberry Pi exclusion**: MAC addresses matching `dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*` are tagged `rpi` and excluded from netboot.xyz PXE (Raspberry Pi uses its own boot flow).

### Data Flow Summary

```
Client → Pi-hole DNS → resolves *.home → 192.168.1.2
Client → Caddy (port 80) → routes by hostname:
  - raphael.home → autossh tunnel :8090 → ai-master (192.168.1.102)
  - jellyfin.home → family_apps (192.168.1.10:8096)
  - immich.home → family_apps (192.168.1.10:2283)
  - wiki.home → 192.168.1.116:8080
  - pihole.home → host.docker.internal:8080
```

### Key Variables (from `pihole.yml`)

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA/Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable hostnames (e.g., `wiki.home`) to IP addresses. Pi-hole is the network's DNS resolver. |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses to devices joining the network. Pi-hole's dnsmasq also handles PXE boot tags. |
| **PXE** | Preboot Execution Environment | Allows machines to boot from the network instead of local disk. The `02-pxe.conf` drop-in serves netboot.xyz images via TFTP. |
| **TFTP** | Trivial File Transfer Protocol | Lightweight file transfer used by PXE clients to download boot images. Enabled via `enable-tftp` in dnsmasq. |
| **SSH** | Secure Shell | Encrypted remote login protocol. `autossh` keeps SSH tunnels alive across network hiccups. |
| **VPN** | Virtual Private Network | Creates encrypted tunnels over public networks. Tailscale provides mesh VPN so you can reach the lab remotely. |
| **IaC** | Infrastructure as Code | Declaring server configs in version-controlled files (Ansible playbooks) instead of manual setup. `pihole.yml` is the IaC for this node. |
| **DNS sinkhole** | — | A DNS server that blocks or redirects unwanted domains. Pi-hole's primary role is filtering ads/trackers at the DNS level. |
| **Reverse proxy** | — | A server that forwards client requests to backend services. Caddy sits in front of all `.home` services, routing by hostname. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:42 PM EST.*
