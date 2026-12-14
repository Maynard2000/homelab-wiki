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

Caddy is configured to listen on port `80` and route requests based on the `Host` header. It is set up as a reverse proxy to the correct backend services. The configuration is managed through an Ansible playbook, ensuring that any changes are applied consistently across the homelab.

### Tailscale

Tailscale is used for secure remote access. An `autossh` tunnel is set up to forward port `8090` to the Raphael web runner on ai-master. This allows for secure access to the web runner from anywhere, as long as the Tailscale network is reachable.

### dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. This ensures that only non-Raspberry Pi devices can boot from the PXE server.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: 53 (DNS), 80 (HTTP)
- **Caddy**: 80 (HTTP)
- **Tailscale**: 4164 (Tailscale control plane)
- **SSH**: 22 (SSH)
- **PXE**: 67 (DHCP), 69 (TFTP)

### systemd

Systemd services are used to manage the components of the networking stack. For example, the `pihole.service` manages the Pi-hole daemon, and the `caddy.service` manages the Caddy server.

### Playbooks

Ansible playbooks are used to automate the deployment and configuration of the networking stack. The `pihole.yml` playbook configures Pi-hole, Caddy, and dnsmasq. The `tailscale.yml` playbook configures Tailscale, and the `autossh.yml` playbook configures the `autossh` tunnel.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **DNS**: Domain Name System - Translates human-readable domain names into IP addresses.
- **Caddy**: A modern, open-source web server that is easy to use and configure.
- **Tailscale**: A network that provides secure, encrypted mesh networking.
- **DHCP**: Dynamic Host Configuration Protocol - Assigns IP addresses to devices on a network.
- **TFTP**: Trivial File Transfer Protocol - A simple file transfer protocol used for booting devices.
- **PXE**: Preboot Execution Environment - A standard for booting computers over a network.
- **SSH**: Secure Shell - A network protocol that provides secure communication over an insecure network.
- **autossh**: A utility that automatically restarts SSH sessions and tunnels.

These components work together to create a robust and secure networking stack for the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:29 PM EST.*
