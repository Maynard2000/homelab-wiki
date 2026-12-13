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

### Reverse Proxy with Caddy

Caddy is configured to listen on port `80` and route requests based on the `Host` header. The configuration is managed via an Ansible playbook that sets up the necessary Caddyfile entries.

### Secure Remote Access with Tailscale

Tailscale is used for encrypted mesh networking, allowing devices to communicate securely without the need for VPNs. An `autossh` tunnel is set up to forward port `8090` to the Raphael web runner on ai-master.

### PXE Boot Service with dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. This ensures that only non-Raspberry Pi devices can boot from the network.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: DNS on `53`, DHCP on `67`, TFTP on `69`
- **Caddy**: Reverse proxy on `80`
- **Tailscale**: Mesh networking (dynamic ports)
- **dnsmasq**: DHCP on `67`, TFTP on `69`

### systemd Services

- **Pi-hole**: `pihole-FTL.service`
- **Caddy**: `caddy.service`
- **Tailscale**: `tailscaled.service`
- **dnsmasq**: `dnsmasq.service`

### Ansible Playbooks

The deployment is automated using Ansible playbooks. Key playbooks include:

- `pihole.yml`: Configures Pi-hole, reverse proxy, PXE TFTP, and dashboard tunnels.
- `caddy.yml`: Sets up Caddy as a reverse proxy.
- `tailscale.yml`: Installs and configures Tailscale for encrypted mesh networking.
- `dnsmasq.yml`: Configures dnsmasq for PXE boot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole**: A DNS sinkhole that blocks ads and trackers.
- **Caddy**: A modern, open-source web server and reverse proxy.
- **Tailscale**: A network tool that provides encrypted mesh networking.
- **dnsmasq**: A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **autossh**: A utility that automatically restarts SSH sessions and tunnels.
- **MAC**: Media Access Control address, uniquely identifying network devices.
- **PXE**: Preboot Execution Environment, a standard for booting computers over a network.
- **BIOS**: Basic Input/Output System, firmware that initializes hardware and loads the operating system.
- **EFI**: Extensible Firmware Interface, a successor to BIOS, providing a more secure and flexible boot process.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:21 AM EST.*
