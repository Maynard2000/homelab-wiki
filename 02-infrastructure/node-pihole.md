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
- Specifies boot files for different clients.

**`05-raphael-dns.conf`** — Custom DNS records for the Raphael web runner:
- Maps `raphael.home` to the pihole node's IP address.

### Caddy Configuration

Caddy is configured to handle HTTP traffic on port 80. It routes requests to the appropriate backend services.

### Autossh Tunnel

An autossh tunnel is set up to provide secure access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090.

---

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **53** — Pi-hole FTL (DNS)
- **80** — Caddy (HTTP)
- **8090** — Autossh tunnel to Raphael web runner

### systemd Services

- **pihole-FTL.service** — Pi-hole FTL service
- **caddy.service** — Caddy service
- **autossh.service** — Autossh tunnel service

### Playbooks

The `pihole.yml` playbook configures the pihole node:

- Installs required packages.
- Configures Pi-hole, Caddy, dnsmasq, and autossh.
- Deploys custom dnsmasq drop-in files.
- Sets up the autossh tunnel.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole FTL**: Fast Lightweight DNS sinkhole, a component of Pi-hole that handles DNS requests.
- **Caddy**: A modern, open-source web server that automates HTTPS and simplifies web server configuration.
- **dnsmasq**: A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **autossh**: A utility that automatically restarts SSH sessions and tunnels, ensuring they remain active.
- **FQDN**: Fully Qualified Domain Name, the complete domain name of a host, including the domain and top-level domain.
- **TFTP**: Trivial File Transfer Protocol, a simple file transfer protocol used for booting and configuration purposes.
- **DHCP**: Dynamic Host Configuration Protocol, a network protocol used to assign IP addresses and other network configuration parameters to devices on a network.
- **MAC Address**: Media Access Control address, a unique identifier assigned to network interfaces for communications at the data link layer of a network segment.
- **SSH Tunnel**: A secure tunnel created using the SSH protocol, allowing encrypted communication between two points over an insecure network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:03 AM EST.*
