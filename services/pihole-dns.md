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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including `tailscale0`, so that VPN-connected devices can also use it as a resolver:

```
pihole-FTL --config dns.listeningMode ALL
```

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed into `/etc/dnsmasq.d/` (mode `0644`, owned by root):

**`02-pxe.conf`** — PXE network boot support. This file:

- Classifies DHCP clients by architecture (BIOS, EFI x86-64) using `dhcp-match` rules.
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi`.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (UEFI) to non-RPi clients, pointing them back to `192.168.1.2` for boot files.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A single static DNS override:

```
address=/raphael.home/192.168.1.2
```

Any change to these drop-in files triggers a `pihole-FTL` restart via an Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This makes the Raphael application reachable locally on the Pi at `127.0.0.1:8090`.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured with two key settings:

| Setting | Command | Purpose |
|---|---|---|
| Subnet route advertisement | `tailscale set --advertise-routes=192.168.1.0/24` | Lets Tailscale peers reach the entire local network through this Pi |
| HTTPS serve | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` | Exposes the Raphael tunnel on port **8443** over Tailscale with TLS, enabling mobile microphone access |

### 5. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed. The playbook creates the directory tree under `/opt/infra/caddy` (with `data/` and `config/` subdirectories, owned by `maynard`) to support a Caddy reverse proxy container that fronts the `.home` services.

### 6. TFTP / PXE Boot Server

The `/opt/infra/pxe` directory (owned by `maynard`) serves as the TFTP root. The playbook downloads Alpine Linux netboot files into this path to support PXE booting of new machines on the network.

---

## How It All Wires Together

### Deployment Flow

The entire stack is provisioned by a single Ansible playbook (`pihole.yml`) targeting the `pihole` host with `become: true` (root). Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. **Installs packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Configures Pi-hole FTL** — sets upstreams, local DNS hosts, listening mode, and enables `/etc/dnsmasq.d` loading.
3. **Deploys dnsmasq drop-ins** — copies `02-pxe.conf` and `05-raphael-dns.conf` into `/etc/dnsmasq.d/`.
4. **Creates directory structure** — `/opt/infra/{caddy/{data,config},pxe}`.
5. **Configures Tailscale** — advertises subnet route, sets up HTTPS serve.
6. **Notifies handler** — restarts `pihole-FTL` systemd unit if dnsmasq configs changed.

### Data Flow Diagram

```
Client Device (192.168.1.x)
  │
  ├─ DNS query ──► Pi-hole FTL (:53, all interfaces)
  │                   ├─ Local records (.home → 192.168.1.2)
  │                   ├─ Dnsmasq drop-ins (PXE, raphael.home)
  │                   └─ Upstream ──► 1.1.1.1 / 1.0.0.1
  │
  ├─ DHCP request ──► Pi-hole DHCP
  │                     └─ PXE boot files via TFTP (:69) from /opt/infra/pxe
  │
  └─ HTTP(S) to .home ──► Caddy reverse proxy (:80/:443)
                            └─ Routes to backend services

Tailscale Peer (remote)
  │
  ├─ Subnet route ──► 192.168.1.0/24 via Pi-hole
  └─ HTTPS :8443 ──► autossh tunnel ──► ai-master:8090 (Raphael)
```

### Key Ports

| Port | Service | Protocol |
|---|---|---|
| 53 | Pi-hole FTL DNS | UDP/TCP |
| 69 | TFTP (PXE boot) | UDP |
| 8090 | Raphael tunnel (local) | TCP |
| 8443 | Tailscale HTTPS serve | TCP |

The systemd unit `pihole-FTL` manages the core DNS/DHCP process. All configuration changes flow through the `pihole-FTL --config` CLI or dnsmasq drop-in files, with restarts handled by Ansible's handler mechanism.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:13 UTC.*
