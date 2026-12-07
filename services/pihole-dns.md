# Pi-hole DNS & Network Services

## Hardware Platform

Pi-hole runs on a **Raspberry Pi 4 Model B Rev 1.1** at IP address `192.168.1.2`. The board carries a quad-core ARM Cortex-A72 (aarch64) clocked at 1500 MHz, with a 29.7 GB MMC block device (`mmcblk0`) and 2 GB of zram swap. Networking is handled by the onboard `bcmgenet` Ethernet controller (`eth0`, gigabit, MAC `dc:a6:32:4d:53:a4`); the Wi-Fi radio (`wlan0`, `brcmfmac`) is present but administratively down.

| Attribute | Value |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| CPU | Cortex-A72, 4 cores @ 1500 MHz (aarch64) |
| Storage | 29.7 GB MMC (`mmcblk0`) + 2 GB zram |
| Network | `eth0` — 1000 Mb/s, `bcmgenet` |
| IP Address | `192.168.1.2` |
| Hostname | `pihole` |

---

## What Is Installed & Configured

The Ansible playbook `pihole.yml` provisions the following software stack on this host:

| Component | Purpose |
|---|---|
| **Pi-hole v6 (FTL)** | Network-wide DNS sinkhole and DHCP server |
| **Dnsmasq drop-ins** | PXE boot support and custom DNS records |
| **autossh** | Persistent SSH tunnel to `ai-master` (`192.168.1.102`) |
| **Docker / Docker Compose** | Container runtime for Caddy reverse proxy |
| **Tailscale** | VPN mesh networking, subnet routing, and HTTPS serving |
| **Caddy** | Reverse proxy (directory structure prepared under `/opt/infra/caddy`) |
| **TFTP server** | PXE boot file delivery from `/opt/infra/pxe` |

---

## Service-by-Service Breakdown

### 1. Pi-hole v6 — DNS Sinkhole & Upstream Resolution

Pi-hole's FTL engine acts as the primary DNS resolver for the entire `192.168.1.0/24` network. It forwards unresolved queries to two upstream providers:

- **1.1.1.1** (Cloudflare)
- **1.0.0.1** (Cloudflare secondary)

The playbook configures upstreams and local DNS host records via the `pihole-FTL` CLI:

```
pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
pihole-FTL --config dns.hosts '["192.168.1.2 pihole.home", ...]'
```

Five local DNS records are registered, all resolving to the Pi-hole host itself (`192.168.1.2`):

| Hostname | Resolves To |
|---|---|
| `pihole.home` | 192.168.1.2 |
| `jellyfin.home` | 192.168.1.2 |
| `immich.home` | 192.168.1.2 |
| `raphael.home` | 192.168.1.2 |
| `wiki.home` | 192.168.1.2 |

These names point to Pi-hole because a reverse proxy (Caddy) running on the same host fronts the actual application backends.

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including `tailscale0`, so VPN clients can reach it for DNS resolution:

```
pihole-FTL --config dns.listeningMode ALL
```

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed to `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. This file:

- Classifies DHCP clients by architecture (BIOS, EFI x86-64) using `dhcp-match` rules.
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi` so they are excluded from generic PXE boot.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-RPi clients, pointing them back to `192.168.1.2` as the boot server.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A single additional DNS record:

```
address=/raphael.home/192.168.1.2
```

Any change to these files triggers a `Restart pihole-FTL` handler to reload the configuration.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This creates a persistent, auto-reconnecting SSH tunnel so that services running on `ai-master` are reachable locally on `192.168.1.2:8090`.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured for two roles:

- **Subnet routing**: The playbook advertises the entire `192.168.1.0/24` subnet over Tailscale (`tailscale set --advertise-routes=192.168.1.0/24`), allowing remote VPN clients to reach all local devices through this Pi.
- **HTTPS serving**: Tailscale Serve is configured to expose `http://127.0.0.1:8090` (the autossh tunnel to Raphael) over HTTPS on port **8443** (`tailscale serve --bg --https=8443 http://127.0.0.1:8090`). This provides secure mobile microphone access to Raphael from outside the LAN.

### 5. Docker, Docker Compose & Caddy

Docker and Docker Compose are installed via `apt`. The playbook creates the directory structure for a Caddy reverse proxy under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories), all owned by user `maynard`. This prepares the host for containerized Caddy deployment that will front the `.home` domain services.

### 6. TFTP / PXE Boot Infrastructure

The directory `/opt/infra/pxe` is created and owned by `maynard`. Combined with the dnsmasq TFTP configuration, this serves as the root for PXE boot files (netboot.xyz images). The playbook also downloads Alpine Linux netboot assets into this path.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is provisioned by the Ansible playbook `homelab-iac/playbooks/pihole.yml`, targeting the `pihole` host with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`.

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Configuration Flow

```
pihole.yml tasks (ordered)
│
├─ apt install: autossh, docker.io, docker-compose, tailscale
├─ pihole-FTL --config misc.etc_dnsmasq_d true
├─ pihole-FTL --config dns.upstreams '["1.1.1.1","1.0.0.1"]'
├─ pihole-FTL --config dns.hosts '[...]'
├─ copy /etc/dnsmasq.d/02-pxe.conf, 05-raphael-dns.conf
│   └─ notify: Restart pihole-FTL (systemd)
├─ mkdir /opt/infra/{caddy/{data,config},pxe}
├─ pihole-FTL --config dns.listeningMode ALL
├─ tailscale set --advertise-routes=192.168.1.0/24
└─ tailscale serve --bg --https=8443 http://127.0.0.1:8090
```

### Network Data Flows

| Flow | Source | Destination | Port/Protocol |
|---|---|---|---|
| DNS resolution | All LAN clients | Pi-hole (`192.168.1.2`) | 53/UDP+TCP |
| Upstream forwarding | Pi-hole FTL | 1.1.1.1, 1.0.0.1 | 53/UDP+TCP |
| PXE boot (TFTP) | PXE clients | Pi-hole | 69/UDP |
| Raphael tunnel | Pi-hole `:8090` | `ai-master` (`192.168.1.102`) | SSH (22) |
| Tailscale subnet route | Remote VPN clients | `192.168.1.0/24` via Pi-hole | Tailscale wireguard |
| Tailscale HTTPS | Mobile/remote clients | Pi-hole `:8443` → `:8090` → ai-master | HTTPS (8443) |

### Systemd Units

The primary systemd unit managed by the playbook is **`pihole-FTL`**, which is restarted via handler whenever dnsmasq drop-in files change. Tailscale runs as its own systemd service (`tailscaled`), installed by the `tailscale` package.

### Key Ports Summary

| Port | Service | Notes |
|---|---|---|
| 53 | Pi-hole FTL (DNS) | Listening on all interfaces |
| 69 | TFTP | PXE boot file delivery |
| 8090 | autossh tunnel | Forwarded to Raphael on ai-master |
| 8443 | Tailscale Serve | HTTPS front for port 8090 |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:20 AM EST.*
