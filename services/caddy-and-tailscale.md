# Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale

## Overview

The `pihole` host (`192.168.1.2`) is the homelab's network gateway node. It runs four tightly-coupled services: **Pi-hole** for DNS and DHCP, **Caddy** as a reverse proxy, **autossh** for persistent tunnels to remote AI nodes, and **Tailscale** for mesh VPN access. All are provisioned by a single Ansible playbook (`homelab-iac/playbooks/pihole.yml`) running under the `maynard` user account with `become: true`.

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

All resolve to the Pi-hole box itself because Caddy sits in front and reverse-proxies to the actual backend.

### Caddy (Reverse Proxy)

Caddy runs in Docker and listens on `:80`. It routes traffic by hostname to the correct backend:

| Hostname | Proxied To |
|---|---|
| `pihole.home` | `host.docker.internal:8080` |
| `jellyfin.home` | `192.168.1.10:8096` |
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.99:8080` |

The `raphael.home` route is protected by HTTP Basic Auth (`basic_auth` with credentials from `secrets.yml`). The default `:80` catch-all also proxies to `host.docker.internal:8080`.

### autossh (Persistent Tunnels)

An autossh tunnel named `raphael-tunnel` forwards local port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is how Caddy on the Pi-hole box can reach the Raphael service running on a different machine.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based mesh networking, enabling secure access to the homelab from outside the LAN.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbook Structure

The playbook (`pihole.yml`) targets `hosts: pihole` with `become: true` and loads secrets from `../vars/secrets.yml`. Key variables:

- `pihole_ip`: `192.168.1.2`
- `family_apps_ip`: `192.168.1.10`
- `ai_master_ip`: `192.168.1.102`
- `tunnel_user`: `maynard`

### Pi-hole Configuration Flow

1. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`
2. **Set upstream DNS** — `pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'`
3. **Set local DNS hosts** — `pihole-FTL --config dns.hosts '[...]'`
4. **Deploy dnsmasq drop-ins** — two files copied to `/etc/dnsmasq.d/`:
   - `02-pxe.conf` — PXE boot support (netboot.xyz for BIOS/EFI, TFTP for Raspberry Pi)
   - `05-raphael-dns.conf` — explicit `address=/raphael.home/192.168.1.2`
5. **Restart pihole-FTL** via handler if drop-ins changed

### Caddy Deployment

The playbook creates the directory structure under `/opt/infra/caddy/` (owned by `maynard`), then copies the `Caddyfile` into place. Caddy runs as a Docker container with `host.docker.internal` allowing it to reach services on the host network.

### Data Flow Summary

```
Client → Pi-hole DNS (resolves *.home → 192.168.1.2)
       → Caddy :80 (routes by hostname)
       → Backend service (local or remote via autossh tunnel)
```

The PXE configuration in `02-pxe.conf` enables network booting: BIOS/EFI clients receive `netboot.xyz` boot images served via TFTP from `/opt/infra/pxe`, while Raspberry Pi MAC addresses are tagged separately for Pi-specific boot handling.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:08 AM EST.*
