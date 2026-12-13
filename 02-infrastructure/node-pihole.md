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
- Sets TFTP root directory to `/opt/infra/pxe`

**`05-raphael-dns.conf`** — Custom DNS records for `raphael.home`:
- Maps `raphael.home` to the node's IP (`192.168.1.2`)

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **53**: Pi-hole FTL (DNS)
- **80**: Caddy (HTTP)
- **8090**: Autossh tunnel to Raphael web runner on `ai-master`

### systemd Services

- **pihole-FTL.service**: Manages Pi-hole FTL service
- **caddy.service**: Manages Caddy service

### Playbooks

The `pihole.yml` playbook configures the node:

- Installs required packages (`autossh`)
- Configures Pi-hole upstream DNS
- Sets up local DNS hosts
- Configures dnsmasq drop-in files
- Sets up autossh tunnel

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole FTL**: Fast Lightweight DNS sinkhole, handles DNS requests and ad-blocking.
- **Caddy**: A reverse proxy and web server, designed to be simple and secure.
- **dnsmasq**: A lightweight DNS forwarder and DHCP server.
- **Autossh**: A utility for maintaining SSH connections over unreliable networks.
- **FQDN**: Fully Qualified Domain Name, the complete domain name for a host.
- **TFTP**: Trivial File Transfer Protocol, used for booting network devices.
- **DHCP**: Dynamic Host Configuration Protocol, assigns IP addresses to devices.
- **PXE Boot**: Preboot Execution Environment, allows devices to boot over the network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:42 PM EST.*
