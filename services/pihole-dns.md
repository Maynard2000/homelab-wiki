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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including the Tailscale tunnel (`dns.listeningMode ALL`), so that VPN-connected devices can also use it as their resolver.

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed to `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. It classifies DHCP clients by architecture (BIOS, EFI x86-64) and by known Raspberry Pi MAC address prefixes (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`). Non-Pi clients matching BIOS or EFI tags are directed to `netboot.xyz.kpxe` or `netboot.xyz.efi` served from the Pi-hole host. Raspberry Pi MACs are tagged `rpi` and excluded from netboot.xyz boot. The file also enables TFTP (`tftp-root=/opt/infra/pxe`) and DHCP logging.

**`05-raphael-dns.conf`** — A single address override: `address=/raphael.home/192.168.1.2`, reinforcing the FTL-level DNS record at the dnsmasq layer.

Any change to these files triggers a `Restart pihole-FTL` handler via systemd.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticating as user `maynard`. This creates a stable local endpoint at `127.0.0.1:8090` on the Pi-hole host, which Tailscale Serve then exposes over HTTPS.

### 4. Tailscale — VPN Mesh, Subnet Routing & HTTPS

Three Tailscale configurations are applied:

| Task | Command | Effect |
|---|---|---|
| Subnet route advertisement | `tailscale set --advertise-routes=192.168.1.0/24` | Makes the entire LAN reachable over the VPN tailnet |
| HTTPS serving | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` | Exposes the Raphael tunnel on port 8443 with TLS |
| Listening mode | `pihole-FTL --config dns.listeningMode ALL` | Pi-hole accepts DNS on `tailscale0` as well as `eth0` |

### 5. Caddy & Docker — Reverse Proxy

Docker and Docker Compose are installed. The directory tree under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories, owned by user `maynard`) is prepared for a Caddy reverse proxy container. This proxy is what makes the five `.home` DNS names resolve to actual web applications despite all pointing at `192.168.1.2`.

### 6. TFTP / PXE Boot Server

The directory `/opt/infra/pxe` serves as the TFTP root. The playbook downloads Alpine Linux netboot images into this path. Combined with the `02-pxe.conf` dnsmasq drop-in, any BIOS or EFI machine on the network that PXE-boots will receive netboot.xyz from this host.

---

## How It Is Deployed & Wired Together

### Deployment Mechanism

Everything is managed by the Ansible playbook **`pihole.yml`**, which targets `hosts: pihole` with `become: true` (root privileges). It pulls secrets from `../vars/secrets.yml` and uses hardware metadata from `homelab-iac/hardware/pihole.yaml`.

### Package Installation

The first task installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Configuration Flow

```
pihole.yml
  │
  ├─ apt install (autossh, docker, tailscale)
  ├─ pihole-FTL --config  (upstreams, hosts, listeningMode, dnsmasq.d toggle)
  ├─ copy → /etc/dnsmasq.d/02-pxe.conf, 05-raphael-dns.conf
  │         └─ notify: restart pihole-FTL (systemd)
  ├─ mkdir → /opt/infra/{caddy/{data,config}, pxe}
  ├─ download Alpine netboot images → /opt/infra/pxe
  ├─ autossh tunnel → ai-master:8090
  ├─ tailscale set --advertise-routes
  └─ tailscale serve --https=8443 → 127.0.0.1:8090
```

### Key Ports & Data Flows

| Port | Service | Direction |
|---|---|---|
| **53** | Pi-hole FTL (DNS) | Inbound from LAN + Tailscale |
| **67** | DHCP (dnsmasq) | Inbound from LAN |
| **69** | TFTP (PXE) | Inbound from LAN |
| **8090** | autossh tunnel endpoint | Local → `ai-master:8090` |
| **8443** | Tailscale Serve HTTPS | Inbound via tailnet → `127.0.0.1:8090` |

### Systemd Integration

The only systemd unit explicitly managed is **`pihole-FTL`**, restarted by the Ansible handler whenever dnsmasq drop-in files change. Pi-hole v6's FTL binary is the single process that handles DNS resolution, DHCP, and TFTP — no separate dnsmasq or TFTP daemon runs independently.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:39 AM EST.*
