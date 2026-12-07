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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including `tailscale0`, so that VPN-attached devices can also use it as a resolver:

```
pihole-FTL --config dns.listeningMode ALL
```

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in configuration files are deployed into `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — Enables PXE (Preboot eXecution Environment) boot support. It classifies DHCP clients by architecture (BIOS, EFI x86-64) and by known Raspberry Pi MAC address prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`). Non-Raspberry-Pi clients matching BIOS or EFI tags are directed to **netboot.xyz** boot files served via TFTP from `/opt/infra/pxe`. A PXE prompt ("Raspberry Pi Boot") is configured for interactive boot selection.

**`05-raphael-dns.conf`** — Adds a static DNS override so that `raphael.home` resolves to `192.168.1.2`.

Any change to these drop-in files triggers a handler that restarts the `pihole-FTL` systemd service to pick up the new configuration.

### 3. autossh — Persistent SSH Tunnel

An **autossh** tunnel named `raphael-tunnel` is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This creates a persistent, auto-reconnecting SSH tunnel so that services running on `ai-master` are reachable locally on `pihole` at `127.0.0.1:8090`.

### 4. Tailscale — VPN Mesh, Subnet Routing & HTTPS

Tailscale is installed and configured with two key settings:

- **Subnet route advertisement**: `tailscale set --advertise-routes=192.168.1.0/24` — this makes the Pi-hole host a subnet router, allowing Tailscale devices outside the LAN to reach all `192.168.1.x` addresses through it.
- **Tailscale Serve**: `tailscale serve --bg --https=8443 http://127.0.0.1:8090` — this exposes the local autossh tunnel (port 8090) over HTTPS on port **8443** via Tailscale's built-in TLS, providing secure mobile access to the Raphael mic interface.

### 5. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed. The playbook creates the directory tree under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories, owned by user `maynard`) to support a Caddy reverse proxy container. Caddy fronts the `.home` domain names, routing traffic from `192.168.1.2` to the appropriate backend services.

### 6. TFTP Server — PXE Boot File Delivery

The TFTP server is enabled through the dnsmasq PXE configuration (`enable-tftp`, `tftp-root=/opt/infra/pxe`). The `/opt/infra/pxe` directory is created by the playbook and serves as the root for boot files (e.g., `netboot.xyz.kpxe`, `netboot.xyz.efi`).

---

## How It Is Deployed & Wired Together

### Deployment Mechanism

Everything is provisioned by the Ansible playbook **`pihole.yml`**, which targets `hosts: pihole` with `become: true` (root privileges). It loads secrets from `../vars/secrets.yml` and uses hardware metadata from `homelab-iac/hardware/pihole.yaml`.

### Package Installation

The playbook installs four packages via `apt`: `autossh`, `docker.io`, `docker-compose`, and `tailscale`.

### Configuration Flow

| Step | Mechanism | Target |
|---|---|---|
| Enable dnsmasq.d loading | `pihole-FTL --config misc.etc_dnsmasq_d true` | Pi-hole FTL |
| Set upstream DNS | `pihole-FTL --config dns.upstreams` | Pi-hole FTL |
| Set local DNS hosts | `pihole-FTL --config dns.hosts` | Pi-hole FTL |
| Set listening mode to ALL | `pihole-FTL --config dns.listeningMode ALL` | Pi-hole FTL |
| Deploy dnsmasq drop-ins | `ansible.builtin.copy` → `/etc/dnsmasq.d/` | Filesystem |
| Create directory tree | `ansible.builtin.file` → `/opt/infra/...` | Filesystem |
| Advertise subnet route | `tailscale set --advertise-routes=...` | Tailscale |
| Configure HTTPS serve | `tailscale serve --bg --https=8443 ...` | Tailscale |

### Data Flow Summary

```
Client on 192.168.1.0/24
  │
  ├─ DNS query ──► Pi-hole FTL (192.168.1.2:53)
  │                   ├─ Blocked? → NXDOMAIN / sinkhole
  │                   ├─ Local host? → 192.168.1.2 (Caddy reverse proxy)
  │                   └─ Unknown? → 1.1.1.1 / 1.0.0.1
  │
  ├─ DHCP request ──► Pi-hole DHCP
  │                     ├─ RPi MAC? → normal DHCP
  │                     └─ Other? → PXE boot via TFTP (/opt/infra/pxe)
  │
  └─ HTTPS to *.home ──► Caddy (192.168.1.2) ──► backend services

Tailscale device (remote)
  │
  ├─ DNS query ──► Pi-hole FTL (via tailscale0, listeningMode ALL)
  ├─ Subnet route ──► 192.168.1.0/24 via Pi-hole subnet router
  └─ HTTPS :8443 ──► Tailscale Serve ──► 127.0.0.1:8090 ──► autossh ──► ai-master:8090
```

### Systemd & Handlers

The `pihole-FTL` systemd unit is the central service. The playbook defines a handler **"Restart pihole-FTL"** that restarts this unit whenever dnsmasq drop-in files change, ensuring configuration consistency without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:06 AM EST.*
