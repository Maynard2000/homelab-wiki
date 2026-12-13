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

Caddy is configured to listen on port `80` and route requests based on the `Host` header. It is deployed as a Docker container and is managed by systemd.

### Tailscale

Tailscale is used for encrypted mesh networking, and an autossh tunnel is set up to forward port `8090` to the Raphael web runner on ai-master.

### dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. This is done through drop-ins in the dnsmasq configuration.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: 53 (DNS), 80 (HTTP), 443 (HTTPS)
- **Caddy**: 80 (HTTP)
- **Tailscale**: 4164 (UDP)
- **Autossh**: 8090 (TCP)

### systemd

Caddy is managed by systemd, with a service file located at `/etc/systemd/system/caddy.service`. The service file ensures that Caddy starts automatically on boot and restarts if it fails.

### Playbooks

The deployment is automated using Ansible playbooks. The `pihole.yml` playbook configures Pi-hole, Caddy, dnsmasq, and Tailscale. It ensures that all services are installed, configured, and running.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole**: A DNS sinkhole that blocks ads and trackers.
- **Caddy**: A modern, open-source web server with automatic HTTPS.
- **Tailscale**: A network tool that provides encrypted mesh networking.
- **Autossh**: A utility that automatically restarts SSH sessions.
- **dnsmasq**: A lightweight DNS forwarder and DHCP server.
- **DHCP**: Dynamic Host Configuration Protocol, used to assign IP addresses dynamically.
- **MAC**: Media Access Control address, uniquely identifying network devices.
- **PXE**: Preboot Execution Environment, used for network booting.
- **SSH**: Secure Shell, a network protocol for secure remote login and command execution.
- **TLS/SSL**: Transport Layer Security/Secure Sockets Layer, providing secure communication over the internet.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:44 PM EST.*
