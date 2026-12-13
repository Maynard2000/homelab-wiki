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

Caddy is configured to listen on port `80` and route requests based on the `Host` header. It is deployed as a Docker container and is managed by systemd.

#### Configuration Files

- **Caddyfile**: Defines the reverse proxy rules and basic authentication.
- **Docker Compose**: Manages the Caddy container.

#### Example Caddyfile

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

Tailscale is used for secure remote access. An `autossh` tunnel is set up to forward port `8090` to the Raphael web runner on ai-master.

#### Configuration

- **Tailscale**: Manages the encrypted mesh network.
- **Autossh**: Manages the SSH tunnel.

#### Example Autossh Command

```sh
autossh -M 0 -o "ServerAliveInterval 60" -o "ServerAliveCountMax 3" -R 8090:ai-master:8090 maynard@tailscale_ip
```

### PXE Boot Service

dnsmasq is configured to serve netboot.xyz images for BIOS and EFI clients, excluding Raspberry Pi MACs.

#### Configuration Files

- **dnsmasq.conf**: Defines the PXE boot settings.
- **dnsmasq.d/02-pxe.conf**: Excludes Raspberry Pi MACs and sets up netboot.xyz.

#### Example dnsmasq.d/02-pxe.conf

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
- **Tailscale**: 4164 (UDP)
- **Autossh**: 8090 (TCP)
- **dnsmasq**: 53 (DNS), 67 (DHCP), 68 (DHCP), 69 (TFTP)

### systemd

- **pihole.service**: Manages the Pi-hole service.
- **caddy.service**: Manages the Caddy service.
- **tailscaled.service**: Manages the Tailscale service.

### Playbooks

- **pihole.yml**: Configures Pi-hole, reverse proxy, PXE TFTP, and dashboard tunnels.
- **caddy.yml**: Deploys and configures Caddy.
- **tailscale.yml**: Manages Tailscale and autossh tunnel.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Pi-hole**: A network-wide ad-blocking DNS sinkhole.
- **Caddy**: A modern, open-source web server and reverse proxy.
- **Tailscale**: A zero-config encrypted network for remote access.
- **Autossh**: A utility for maintaining SSH connections over unreliable networks.
- **DHCP**: Dynamic Host Configuration Protocol for IP address assignment.
- **TFTP**: Trivial File Transfer Protocol for booting network devices.
- **MAC**: Media Access Control address for network devices.
- **SSH**: Secure Shell for secure remote login and command execution.
- **DNS**: Domain Name System for mapping human-readable domain names to IP addresses.
- **HTTP**: Hypertext Transfer Protocol for web communication.
- **HTTPS**: Hypertext Transfer Protocol Secure for secure web communication.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:16 AM EST.*
