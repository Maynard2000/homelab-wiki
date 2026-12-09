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

Caddy runs in Docker and listens on `:80`. It routes traffic by hostname to the correct backend service:

| Route | Backend |
|---|---|
| `immich.home` | `192.168.1.10:2283` |
| `raphael.home` | `host.docker.internal:8090` |
| `wiki.home` | `192.168.1.116:8080` |

- **`raphael.home`** is protected with HTTP Basic Auth (credentials from `secrets.yml`).
- **`:8081`** serves a PXE file browser rooted at `/srv/pxe`.
- Caddy config and TLS data persist under `/opt/infra/caddy/config/` and `/opt/infra/caddy/data/`.

### autossh (SSH Tunnels)

The playbook defines an autossh tunnel named `raphael-tunnel` that forwards port `8090` to the Raphael Web Runner on `ai-master` (`192.168.1.102`). This is how Caddy reaches `host.docker.internal:8090` — the tunnel makes the remote service appear as a local port on the Pi-hole box.

### Tailscale (Mesh VPN)

Tailscale is installed to provide WireGuard-based mesh networking, allowing remote access to the homelab without port forwarding. It is installed via `apt` and managed as a systemd service.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbook Flow

The playbook (`pihole.yml`) executes these steps in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale`.
2. **Enable Pi-hole v6 dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — Cloudflare `1.1.1.1` and `1.0.0.1`.
4. **Set local DNS hosts** — five `.home` entries all pointing to `192.168.1.2`.
5. **Deploy dnsmasq drop-ins** — two config files:
   - `02-pxe.conf` — PXE boot support (netboot.xyz for BIOS/EFI, TFTP for Raspberry Pi).
   - `05-raphael-dns.conf` — explicit `address=/raphael.home/192.168.1.2`.
6. **Create directory structure** — `/opt/infra/caddy/{config,data}` and `/opt/infra/pxe`, owned by `maynard`.
7. **Deploy Caddyfile & Docker Compose** — Caddy runs as a container with host networking.
8. **Configure autossh** — persistent tunnel for port `8090` to `ai-master`.

### Data Flow Diagram

```
Client Device
  → DNS query to Pi-hole (192.168.1.2)
  → Resolves wiki.home → 192.168.1.2
  → HTTP request hits Caddy :80
  → Caddy reverse-proxies to 192.168.1.116:8080
```

For `raphael.home`, the flow includes the autossh tunnel:

```
Client → Caddy :80 → host.docker.internal:8090
  → autossh tunnel → ai-master (192.168.1.102):8090
```

### Key Ports

| Port | Service |
|---|---|
| `:80` | Caddy HTTP reverse proxy |
| `:8081` | PXE file browser |
| `:8090` | autossh tunnel → Raphael |
| `:53` | Pi-hole DNS |

### Secrets & Variables

Sensitive values (auth hashes, SSH keys) are loaded from `../vars/secrets.yml`. Infrastructure IPs are defined as playbook vars: `pihole_ip`, `family_apps_ip`, `ai_master_ip`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-08 11:39 PM EST.*
