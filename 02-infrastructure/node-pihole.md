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

**`05-raphael-dns.conf`** — Custom DNS records for the lab:
- Maps `raphael.home` to the pihole node's IP.

### Caddy Configuration

Caddy is configured to handle HTTP traffic on port 80. The configuration file is located at `/etc/caddy/Caddyfile` and includes routes for various services hosted on the pihole node.

### Autossh Tunnel

An autossh tunnel is set up to provide secure access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090. The tunnel is configured to start automatically at boot.

---

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **53** — Pi-hole FTL (DNS)
- **80** — Caddy (HTTP)
- **8090** — Autossh tunnel to Raphael web runner on `ai-master`

### systemd Services

- `pihole-FTL.service` — Pi-hole FTL service
- `caddy.service` — Caddy service
- `autossh.service` — Autossh tunnel service

### Playbooks

The deployment is managed using Ansible playbooks. The main playbook `pihole.yml` is located at `~/homelab-iac/playbooks/pihole.yml`. It includes tasks for installing required packages, configuring DNS, setting up Caddy, and managing the autossh tunnel.

The playbook uses variables defined in `~/homelab-iac/vars/pihole.yml`, which includes details such as IP addresses, upstream DNS servers, and custom DNS records.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **DNS Sinkhole:** A network device that blocks unwanted DNS requests, effectively ad-blocking.
- **Pi-hole FTL:** The Fast Lightweight DNS Resolver for Pi-hole, providing high-performance DNS filtering.
- **Caddy:** A modern, open-source web server that is easy to configure and use.
- **dnsmasq:** A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **PXE Boot Server:** A server that allows network booting of computers over the network.
- **Autossh:** A utility that automatically restarts SSH sessions and tunnels, ensuring they remain active even if the connection is lost.
- **FQDN:** Fully Qualified Domain Name, a unique name for a computer on a network.
- **TFTP:** Trivial File Transfer Protocol, used for transferring small files over a network.
- **DHCP:** Dynamic Host Configuration Protocol, used to automatically assign IP addresses to devices on a network.
- **SSH Tunnel:** A secure tunnel over SSH, allowing encrypted communication between two points on a network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:37 AM EST.*
