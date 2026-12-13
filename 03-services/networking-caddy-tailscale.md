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

Caddy is configured to listen on port `80` and route requests based on the `Host` header. The configuration is managed via an Ansible playbook, ensuring that any changes are automatically applied.

### Tailscale

Tailscale is used for secure, encrypted mesh networking. An `autossh` tunnel is set up to forward port `8090` to the Raphael web runner on ai-master, ensuring secure remote access.

### dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. This ensures that only non-Raspberry Pi devices can boot from the PXE server.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: 53 (DNS), 80 (HTTP), 443 (HTTPS)
- **Caddy**: 80 (HTTP)
- **Tailscale**: 41641 (Tailscale control plane)
- **autossh**: 8090 (forwarded to Raphael web runner)

### systemd

- **Pi-hole**: `pihole.service`
- **Caddy**: `caddy.service`
- **Tailscale**: `tailscaled.service`
- **autossh**: `raphael-tunnel.service`

### Playbooks

The deployment is managed via Ansible playbooks, ensuring that all components are configured and running correctly. The main playbook (`pihole.yml`) handles the configuration of Pi-hole, Caddy, dnsmasq, and the `autossh` tunnel.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **DNS**: Domain Name System — Translates human-readable domain names into IP addresses.
- **Caddy**: A modern, open-source web server that automatically handles HTTPS.
- **Tailscale**: A network tool that provides encrypted, peer-to-peer networking.
- **autossh**: A utility that automatically restarts SSH sessions and tunnels.
- **DHCP**: Dynamic Host Configuration Protocol — Assigns IP addresses to devices on a network.
- **PXE**: Preboot Execution Environment — Allows a computer to boot from a network.
- **MAC**: Media Access Control — A unique identifier assigned to network interfaces for communications at the data link layer of a network segment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:38 AM EST.*
