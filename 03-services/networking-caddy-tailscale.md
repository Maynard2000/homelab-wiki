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

Caddy is configured to listen on port `80` and route requests based on the `Host` header. It is set up to handle basic authentication and forward requests to the appropriate backend services.

### Tailscale

Tailscale is used for secure remote access. An `autossh` tunnel is configured to forward port `8090` to the Raphael web runner on ai-master.

### dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. This ensures that Raspberry Pi clients do not attempt to boot from the PXE server.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: 53 (DNS), 80 (HTTP), 443 (HTTPS)
- **Caddy**: 80 (HTTP)
- **Tailscale**: 4164 (Tailscale control plane)
- **autossh**: 8090 (forwarded to Raphael web runner)

### systemd

- **Pi-hole**: `pihole.service`
- **Caddy**: `caddy.service`
- **Tailscale**: `tailscaled.service`
- **autossh**: `raphael-tunnel.service`

### Playbooks

The deployment is managed using Ansible playbooks. The `pihole.yml` playbook configures Pi-hole, Caddy, dnsmasq, and the `autossh` tunnel.

```yaml
# pihole.yml
---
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
          - dnsmasq
          - caddy
          - tailscale

    - name: Configure dnsmasq
      ansible.builtin.lineinfile:
        path: /etc/dnsmasq.d/{{ item.name }}
        line: "{{ item.content }}"
      loop: "{{ dnsmasq_configs }}"

    - name: Configure autossh tunnel
      ansible.builtin.copy:
        content: |
          #!/bin/bash
          autossh -M 0 -f -N -R {{ item.port }}:localhost:8090 {{ tunnel_user }}@ai-master
        dest: /usr/local/bin/{{ item.name }}
        mode: '0755'
      loop: "{{ autossh_tunnels }}"

    - name: Enable and start services
      ansible.builtin.systemd:
        name: "{{ item.name }}"
        state: started
        enabled: yes
      loop:
        - name: pihole
          state: enabled
        - name: caddy
          state: enabled
        - name: tailscaled
          state: enabled
        - name: raphael-tunnel
          state: enabled
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole**: A network-level ad blocker that operates as a DNS sinkhole.
- **Caddy**: A modern, open-source web server that is easy to configure and use.
- **Tailscale**: A network tool that provides encrypted mesh networking.
- **dn

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:39 PM EST.*
