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

**`05-raphael-dns.conf`** — Custom DNS records:
- Maps `raphael.home` to the pihole node's IP.

### Caddy Configuration

Caddy is configured to handle HTTP traffic on port 80. It routes requests to the appropriate services based on the domain name.

### Autossh Tunnel

An autossh tunnel is set up to provide secure access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090.

---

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

The `pihole.yml` playbook is used to configure the pihole node. It handles the installation of required packages, configuration of DNS, reverse proxy, PXE boot, and autossh tunnel.

```yaml
- name: Configure Pi-hole, Reverse Proxy, PXE TFTP, and Dashboard Tunnels
  hosts: pihole
  become: true

  vars_files:
    - ../vars/secrets.yml

  vars:
    pihole_ip: "192.168.1.2"
    family_apps_ip: "192.168.1.10"
    ai_master_ip: "192.168.1.102"
    tunnel_user: "maynard"

    pihole_upstreams:
      - "1.1.1.1"
      - "1.0.0.1"

    pihole_hosts:
      - "192.168.1.2 pihole.home"
      - "192.168.1.2 jellyfin.home"
      - "192.168.1.2 immich.home"
      - "192.168.1.2 raphael.home"
      - "192.168.1.2 wiki.home"

    dnsmasq_configs:
      - name: "02-pxe.conf"
        content: |
          dhcp-match=set:bios,option:client-arch,0
          dhcp-match=set:efi-x86_64,option:client-arch,7
          dhcp-match=set:efi-x86_64,option:client-arch,9

          dhcp-mac=set:rpi,dc:a6:32:*:*:*
          dhcp-mac=set:rpi,e4:5f:01:*:*:*
          dhcp-mac=set:rpi,d8:3a:dd:*:*:*
          dhcp-mac=set:rpi,2c:cf:67:*:*:*

          log-dhcp
          enable-tftp
          tftp-root=/opt/infra/pxe
          pxe-prompt="Raspberry Pi Boot",0
          pxe-service=0,"Raspberry Pi Boot"

          dhcp-boot=tag:bios,tag:!rpi,netboot.xyz.kpxe,,{{ pihole_ip }}
          dhcp-boot=tag:efi-x86_64,tag:!rpi,netboot.xyz.efi,,{{ pihole_ip }}
      - name: "05-raphael-dns.conf"
        content: |
          address=/raphael.home/{{ pihole_ip }}

    autossh_tunnels:
      - name: "raphael-tunnel"
        description: "SSH Tunnel to Raphael Web Runner on ai-master"
        port: 8090

  tasks:
    - name: Install required packages
      ansible.builtin.apt:
        name:
          - autossh
          - caddy
          - dnsmasq
          - pihole-FTL
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole FTL:** Fast Lightweight DNS sinkhole, a component of Pi-hole that handles DNS requests.
- **Caddy:** A modern, open-source web server that simplifies the process of setting up HTTP servers.
- **dnsmasq:** A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **autossh:** A utility for automatically restarting SSH sessions and tunnels.
- **FQDN:** Fully Qualified Domain Name, a unique name for a device on a network.
- **TFTP:** Trivial File Transfer Protocol, a simple protocol for transferring files over a network.
- **DHCP:** Dynamic Host Configuration Protocol, a network protocol used to assign IP addresses to devices on a network.
- **SSH:** Secure Shell, a network protocol that provides secure encrypted communication between two computers.
- **Tunnel:** A secure connection between two points over an insecure network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:19 PM EST.*
