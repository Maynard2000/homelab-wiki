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

All resolve to `192.168.1.2` — Caddy then routes each hostname to the correct backend.

### Caddy (Reverse Proxy)

Caddy runs as a Docker container listening on port `80`. Its `Caddyfile` (deployed to `/opt/infra/caddy/Caddyfile`) defines routing rules:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` (basic auth) |
| `wiki.home` | `192.168.1.116:8080` |

The `host.docker.internal` references point back to the Pi-hole host itself, where the autossh tunnel and local services listen. The `raphael.home` route is protected by HTTP basic auth using credentials from `secrets.yml`.

### autossh (Persistent Tunnels)

`autossh` maintains resilient SSH tunnels from the Pi-hole node to remote AI nodes. The playbook defines one tunnel:

- **raphael-tunnel**: SSH tunnel to the Raphael Web Runner on `ai-master` (`192.168.1.102`), forwarding local port `8090`. This is what Caddy proxies `raphael.home` to via `host.docker.internal:8090`.

### Tailscale (Mesh VPN)

Tailscale provides WireGuard-based mesh networking, allowing secure access to all homelab services from anywhere without exposing ports to the internet. It is installed via `apt` and configured out-of-band.

### PXE Boot Server

The playbook also configures Pi-hole's DHCP to serve PXE boot files from `/opt/infra/pxe/`. Two `dnsmasq.d` drop-ins handle this:

- **`02-pxe.conf`**: Matches BIOS and EFI x86_64 clients, serves `netboot.xyz.kpxe` and `netboot.xyz.efi` from the Pi-hole node. Raspberry Pi MAC addresses are excluded (tagged `rpi`).
- **`05-raphael-dns.conf`**: Adds an explicit `address=/raphael.home/192.168.1.2` dnsmasq directive as a belt-and-suspenders DNS override.

---

## 3. How It's Wired Together

### Data Flow

1. A client on the LAN queries `wiki.home` → Pi-hole resolves it to `192.168.1.2`.
2. The HTTP request hits Caddy on port `80`.
3. Caddy matches the `Host` header and reverse-proxies to `192.168.1.116:8080`.
4. For `raphael.home`, the request goes through basic auth, then to `host.docker.internal:8090` — which is the autossh tunnel endpoint forwarding to `ai-master` (`192.168.1.102`).

### Key Ports

| Service | Port | Role |
|---|---|---|
| Caddy | `80` | HTTP reverse proxy |
| autossh tunnel | `8090` | Raphael Web Runner |
| Pi-hole FTL | `53` | DNS resolver |
| Tailscale | varies | Mesh VPN |

### Deployment Details

- **Playbook**: `homelab-iac/playbooks/pihole.yml`, targeting `hosts: pihole`, `become: true`.
- **Secrets**: Loaded from `../vars/secrets.yml` (includes `raphael_auth_user`, `raphael_auth_hash`, `family_apps_ip`).
- **Directory structure**: `/opt/infra/caddy/` (config, data, config), `/opt/infra/pxe/` — all owned by `maynard`.
- **Pi-hole v6 config**: Uses `pihole-FTL --config` CLI rather than editing config files directly. The `misc.etc_dnsmasq_d` flag is set to `true` to enable loading of `/etc/dnsmasq.d/` drop-ins.
- **dnsmasq drop-ins**: Deployed via `ansible.builtin.copy` with a `Restart pihole-FTL` handler notification.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Pi-hole resolves `.home` hostnames to local IPs |
| **DHCP** | Dynamic Host Configuration Protocol | Pi-hole assigns IPs and serves PXE boot tags |
| **PXE** | Preboot Execution Environment | Enables network booting via `netboot.xyz` |
| **FTL** | Fast Telemetry Layer | Pi-hole v6's core DNS engine (`pihole-FTL`) |
| **VPN** | Virtual Private Network | Tailscale provides encrypted remote access |
| **SSH** | Secure Shell | autossh tunnels ride over SSH to remote nodes |
| **HTTP** | HyperText Transfer Protocol | Caddy proxies plain HTTP on port 80 |
| **IaC** | Infrastructure as Code | The entire setup is declarative Ansible |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:04 PM EST.*
