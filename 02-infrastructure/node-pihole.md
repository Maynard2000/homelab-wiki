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

**`05-raphael-dns.conf`** — Custom DNS records:
- Maps `raphael.home` to the node's IP address.

### Caddy Configuration

Caddy is configured to handle HTTP traffic on port 80. The configuration file is located at `/etc/caddy/Caddyfile` and includes routes for various services running on the node.

### Autossh Tunnel

An autossh tunnel is set up to provide secure access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090. The tunnel is configured to start automatically at boot.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **53** — Pi-hole FTL (DNS)
- **80** — Caddy (HTTP)
- **8090** — Autossh tunnel to Raphael web runner on `ai-master`

### systemd Services

- **pihole-FTL.service** — Pi-hole FTL service
- **caddy.service** — Caddy service
- **autossh.service** — Autossh tunnel service

### Playbooks

The deployment is managed using Ansible playbooks. The main playbook `pihole.yml` is located at `~/homelab-iac/playbooks/pihole.yml`. It includes tasks for installing required packages, configuring DNS, setting up Caddy, and managing the autossh tunnel.

### Example Playbook Task

```yaml
- name: Install required packages
  ansible.builtin.apt:
    name:
      - autossh
      - caddy
      - dnsmasq
    state: present
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole FTL**: The Fast Lightweight DNS sinkhole engine used by Pi-hole for ad-blocking.
- **Caddy**: A modern, open-source web server that automates the setup and management of HTTPS.
- **dnsmasq**: A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **autossh**: A utility for automatically restarting SSH sessions and tunnels.
- **FQDN**: Fully Qualified Domain Name, a unique name for a host on the internet.
- **TFTP**: Trivial File Transfer Protocol, used for transferring files between hosts on a network.
- **DHCP**: Dynamic Host Configuration Protocol, used to automatically assign IP addresses to devices on a network.
- **PXE**: Preboot Execution Environment, a standard for booting computers over a network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:46 PM EST.*
