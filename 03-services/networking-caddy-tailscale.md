# Networking: Pi-hole DNS, Caddy & Tailscale

## 1. Purpose & Architecture

The homelab networking stack delivers four core services from a single host — the Pi-hole node (`pihole` / `192.168.1.2`):

- **DNS resolution with ad-blocking** — Pi-hole v6 resolves all local `.home` names and forwards upstream queries to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **Reverse proxying** — Caddy runs in Docker, listening on port `80`, routing requests to the correct backend by `Host` header.
- **Secure remote access** — Tailscale provides encrypted mesh networking; an **autossh** tunnel forwards port `8090` to the Raphael web runner on ai-master (`192.168.1.102`).
- **PXE boot service** — dnsmasq drop-ins serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.

The architecture is layered. Pi-hole sits at the DNS layer, mapping every `.home` service to `192.168.1.2`. Caddy then inspects the `Host` header and proxies to the real backend — which may be on the same host, on `family_apps` (`192.168.1.10`), or through an SSH tunnel to ai-master.

A request to `http://raphael.home` flows:

> Client → Pi-hole DNS → Caddy (`:80`) → basic auth gate → autossh tunnel → `host.docker.internal:8090` → Raphael runner on ai-master.

## 2. Configuration & Components

### DNS & Hosts

Pi-hole v6 is configured entirely via `pihole-FTL --config` commands in the Ansible playbook — no manual edits. Local DNS host entries map all `.home` services to the Pi-hole IP:

| Hostname | Resolves To |
|---|---|
| `pihole.home` | `192.168.1.2` |
| `jellyfin.home` | `192.168.1.2` |
| `immich.home` | `192.168.1.2` |
| `raphael.home` | `192.168.1.2` |
| `wiki.home` | `192.168.1.2` |

All resolve to `192.168.1.2` because Caddy — running on the same host — acts as the universal reverse proxy.

### Caddy

Caddy is configured to run in Docker and listens on port `80`. It routes requests to the correct backend based on the `Host` header. The configuration is managed via an Ansible playbook, which ensures that Caddy is always up-to-date with the latest settings.

### Tailscale

Tailscale is used for secure remote access. An **autossh** tunnel is set up to forward port `8090` to the Raphael web runner on ai-master. This allows for secure access to the web runner from anywhere with a Tailscale account.

### dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. This ensures that only non-Raspberry Pi devices can boot from the network.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: 53 (DNS), 80 (HTTP), 443 (HTTPS)
- **Caddy**: 80 (HTTP)
- **Tailscale**: 41641 (Tailscale control plane)
- **Autossh**: 8090 (forwarded to Raphael web runner)

### systemd

Systemd services are used to manage the components of the networking stack. For example, the `pihole.service` ensures that Pi-hole is running, and the `caddy.service` ensures that Caddy is running and listening on port `80`.

### Playbooks

Ansible playbooks are used to deploy and configure the components of the networking stack. The `pihole.yml` playbook configures Pi-hole, Caddy, and dnsmasq. The `tailscale.yml` playbook configures Tailscale, and the `autossh.yml` playbook configures the autossh tunnel.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **DNS**: Domain Name System — a hierarchical and decentralized naming system for computers, services, or any resource connected to the Internet or a private network.
- **Caddy**: A modern, open-source web server with automatic HTTPS.
- **Tailscale**: A network tool that provides encrypted mesh networking.
- **Autossh**: A utility for automatically restarting SSH sessions and tunnels.
- **DHCP**: Dynamic Host Configuration Protocol — a network protocol used to assign IP addresses to devices on a network.
- **PXE**: Preboot Execution Environment — a specification for booting computers over a network.
- **MAC**: Media Access Control — a unique identifier assigned to network interfaces for communications at the data link layer of a network segment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:25 PM EST.*
