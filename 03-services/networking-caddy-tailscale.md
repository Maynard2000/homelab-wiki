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

Caddy is configured to listen on port `80` and route requests based on the `Host` header. It is deployed as a Docker container and can be configured using a Caddyfile. The Caddyfile for the homelab setup might look like this:

```caddyfile
:80 {
    reverse_proxy /raphael.home http://host.docker.internal:8090 {
        header_up Host {http.request.host}
    }
    reverse_proxy /jellyfin.home http://family_apps:8080
    reverse_proxy /immich.home http://family_apps:3000
    reverse_proxy /wiki.home http://wiki:80
}
```

### Tailscale

Tailscale is used for encrypted mesh networking. The `autossh` tunnel is configured to forward port `8090` to the Raphael web runner on ai-master. The `autossh` command might look like this:

```sh
autossh -M 0 -f -N -R 8090:ai-master:8090 maynard@tailscale_ip
```

### dnsmasq

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs. The dnsmasq configuration might look like this:

```sh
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

dhcp-boot=tag:bios,tag:!rpi,netboot.xyz.kpxe,,192.168.1.2
dhcp-boot=tag:efi-x86_64,tag:!rpi,netboot.xyz.efi,,192.168.1.2
```

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Pi-hole**: 53 (DNS), 80 (HTTP), 443 (HTTPS)
- **Caddy**: 80 (HTTP)
- **Tailscale**: 4164 (Tailscale control plane), 8090 (SSH tunnel)
- **dnsmasq**: 53 (DNS), 67 (DHCP), 68 (DHCP), 69 (TFTP)

### systemd

Pi-hole and Caddy are managed by systemd services. The Pi-hole service might look like this:

```ini
[Unit]
Description=Pi-hole DNS server
After=network.target

[Service]
User=pihole
Group=pihole
ExecStart=/usr/local/bin/pihole-FTL
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

The Caddy service might look like this:

```ini
[Unit]
Description=Caddy web server
Documentation=https://caddyserver.com/docs
After=network.target

[Service]
User=caddy
Group=caddy
ExecStart=/usr/bin/caddy run --config /etc/caddy/Caddyfile --environ --restart=always
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Playbooks

The Ansible playbook for configuring the Pi-hole node might look like this:

```yaml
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

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:00 AM EST.*
