# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node (`192.168.1.2`) serves as the homelab's network infrastructure gateway, handling three critical roles:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a native service host, with Docker available for auxiliary workloads. It acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

Architecture is straightforward:
- Pi-hole FTL handles DNS on port 53.
- Caddy handles HTTP on port 80.
- dnsmasq drop-in configs extend Pi-hole's built-in dnsmasq for PXE boot and custom DNS records.
- An autossh tunnel provides access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090.

**Status:** `active` — defined, detected, and future states all align. Drift: **none**.

---

## 2. Configuration & Components

### DNS Configuration

Pi-hole v6 is configured via CLI (`pihole-FTL --config`) rather than legacy config files:

- **Upstream DNS:** `1.1.1.1`, `1.0.0.1`
- **Local DNS hosts** (all resolve to `192.168.1.2`):

| FQDN | Purpose |
|------|---------|
| `pihole.home` | This node |
| `jellyfin.home` | Media server |
| `immich.home` | Photo management |
| `raphael.home` | AI/RAG interface |
| `wiki.home` | Knowledge base |

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:
- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients.
- Configures DHCP options for PXE boot.
- Sets TFTP root directory to `/opt/infra/pxe`.

**`05-raphael-dns.conf`** — Custom DNS records for the Raphael web runner:
- Maps `raphael.home` to the node's IP address.

### Caddy Configuration

Caddy is configured to handle HTTP traffic on port 80. The configuration file is located at `/etc/caddy/Caddyfile` and includes routes for various services.

### Autossh Tunnel

An autossh tunnel is set up to provide secure access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090. The tunnel is configured to start automatically at boot.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **53:** Pi-hole FTL (DNS)
- **80:** Caddy (HTTP)
- **22:** SSH (for management)
- **8090:** Autossh tunnel to Raphael web runner

### systemd Services

- **pihole-FTL.service:** Manages the Pi-hole FTL service.
- **caddy.service:** Manages the Caddy web server.
- **autossh.service:** Manages the autossh tunnel to the Raphael web runner.

### Playbooks

The deployment is managed using Ansible playbooks. The main playbook `pihole.yml` configures the node with the necessary services and settings. The playbook includes tasks for:

- Installing required packages.
- Configuring Pi-hole, Caddy, and dnsmasq.
- Setting up the autossh tunnel.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole FTL:** The Fast Lightweight DNS sinkhole engine used by Pi-hole for ad-blocking.
- **Caddy:** A modern, open-source web server and reverse proxy.
- **dnsmasq:** A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **autossh:** A utility for automatically maintaining SSH tunnels.
- **FQDN:** Fully Qualified Domain Name, the complete name of a domain or host on the Internet.
- **TFTP:** Trivial File Transfer Protocol, used for transferring files between a client and a server over a network.
- **DHCP:** Dynamic Host Configuration Protocol, used to automatically assign IP addresses to devices on a network.
- **SSH:** Secure Shell, a network protocol for secure remote login and command-line access to computer systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:59 AM EST.*
