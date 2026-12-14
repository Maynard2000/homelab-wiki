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

Tailscale is used for encrypted mesh networking. An `autossh` tunnel is set up to forward port `8090` to the Raphael web runner on ai-master.

### dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. This is done through drop-ins in the dnsmasq configuration.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: 53 (DNS), 80 (HTTP), 443 (HTTPS)
- **Caddy**: 80 (HTTP)
- **Tailscale**: 4164 (Tailscale control plane)
- **Autossh**: 8090 (forwarded to Raphael web runner)

### systemd

- **Pi-hole**: `pihole.service`
- **Caddy**: `caddy.service`
- **Tailscale**: `tailscaled.service`
- **Autossh**: `raphael-tunnel.service`

### Playbooks

The deployment is managed using Ansible playbooks. The main playbook is `pihole.yml`, which includes tasks for installing required packages, configuring Pi-hole, setting up Caddy, Tailscale, and autossh tunnels.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole**: A network-wide ad-blocking DNS sinkhole.
- **Caddy**: A modern, open-source web server with automatic HTTPS.
- **Tailscale**: A private network built on top of UDP.
- **Autossh**: A utility for automatically restarting SSH sessions and tunnels.
- **DNS**: Domain Name System, translating human-readable domain names into IP addresses.
- **HTTP**: Hypertext Transfer Protocol, the protocol used for transmitting data on the web.
- **HTTPS**: Hypertext Transfer Protocol Secure, an extension of HTTP that provides encrypted communication.
- **MAC**: Media Access Control, a unique identifier assigned to network interfaces for communications at the data link layer of a network segment.
- **PXE**: Preboot Execution Environment, a network boot protocol that allows a computer to boot from a network server.
- **SSH**: Secure Shell, a network protocol for secure remote login and command-line access to computers.
- **TFTP**: Trivial File Transfer Protocol, a simple file transfer protocol used for booting and configuration purposes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:06 PM EST.*
