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

Caddy is configured to run in Docker, listening on port `80` and routing requests based on the `Host` header. The configuration includes a basic authentication gate before forwarding requests to the appropriate backend.

### Tailscale

Tailscale is used for secure remote access. An `autossh` tunnel is set up to forward port `8090` to the Raphael web runner on ai-master (`192.168.1.102`).

### dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. This ensures that Raspberry Pi clients are not served netboot.xyz images.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: DNS on `53`, DHCP on `67`, TFTP on `69`
- **Caddy**: HTTP on `80`
- **Tailscale**: SSH tunnel on `8090`
- **dnsmasq**: DHCP on `67`, TFTP on `69`

### systemd

- **Pi-hole**: `pihole.service`
- **Caddy**: `caddy.service`
- **Tailscale**: `tailscaled.service`

### Playbooks

The deployment is managed via Ansible playbooks. The `pihole.yml` playbook configures Pi-hole, Caddy, dnsmasq, and the Tailscale autossh tunnel.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **DNS**: Domain Name System — translates human-readable domain names into IP addresses.
- **Caddy**: A modern, open-source web server that automates TLS and simplifies configuration.
- **Tailscale**: A network that provides encrypted mesh networking, allowing devices to communicate securely without a VPN.
- **DHCP**: Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network.
- **TFTP**: Trivial File Transfer Protocol — a simple file transfer protocol used for booting network devices.
- **MAC**: Media Access Control — a unique identifier assigned to network interfaces for communications at the data link layer of a network segment.
- **SSH**: Secure Shell — a network protocol that provides secure encrypted communication between two networked computers.
- **PXE**: Preboot Execution Environment — a network boot protocol that allows a computer to boot from a network server.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:41 PM EST.*
