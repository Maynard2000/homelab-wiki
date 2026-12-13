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

**`05-raphael-dns.conf`** — Custom DNS records for `raphael.home`:
- Maps `raphael.home` to `192.168.1.2`.

### Caddy Configuration

Caddy is configured to handle HTTP traffic on port 80. The configuration file is located at `/etc/caddy/Caddyfile` and includes routes for various services running on the homelab.

### Autossh Tunnel

An autossh tunnel is set up to provide secure access to the Raphael web runner on `ai-master` (`192.168.1.102`) via port 8090. The tunnel is configured to start automatically at boot.

---

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **53:** Pi-hole FTL (DNS)
- **80:** Caddy (HTTP)
- **8090:** Autossh tunnel to Raphael web runner on `ai-master`

### systemd Services

- **pihole-FTL.service:** Manages the Pi-hole FTL service.
- **caddy.service:** Manages the Caddy service.
- **autossh.service:** Manages the autossh tunnel service.

### Playbooks

The deployment is managed using Ansible playbooks. The main playbook is `pihole.yml`, which includes tasks for installing required packages, configuring DNS, setting up Caddy, and managing the autossh tunnel.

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
        state: present

    - name: Configure dnsmasq
      ansible.builtin.lineinfile:
        path: /etc/dnsmasq.d/{{ item.name }}
        line: "{{ item.content }}"
        state: present
      loop: "{{ dnsmasq_configs }}"

    - name: Configure Caddy
      ansible.builtin.copy:
        src: /path/to/Caddyfile
        dest: /etc/caddy/Caddyfile
        state: present

    - name: Start and enable services
      ansible.builtin.systemd:
        name: "{{ item.name }}"
        state: started
        enabled: true
      loop:
        - { name: pihole-FTL.service }
        - { name: caddy.service }
        - { name: autossh.service }
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole FTL:** Fast Lightweight DNS sinkhole, a component of Pi-hole used for blocking DNS requests.
- **Caddy:** A modern, open-source web server that automates HTTPS and simplifies web server configuration.
- **dnsmasq:** A lightweight, easy-to-configure DNS forwarder and DHCP server.
- **autossh:** A utility for automatically restarting SSH sessions and tunnels.
- **FQDN:** Fully Qualified Domain Name, the complete domain name for a specific resource.
- **TFTP:** Trivial File Transfer Protocol, a simple file transfer protocol used for booting computers over a network.
- **SSH Tunnel:** A secure tunnel over SSH, allowing encrypted communication

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:15 AM EST.*
