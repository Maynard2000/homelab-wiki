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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including the Tailscale interface (`dns.listeningMode ALL`), so that VPN-connected devices can also use it for DNS resolution.

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed into `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. This file:

- Matches client architectures (BIOS x86, EFI x86-64) via DHCP option 67.
- Identifies Raspberry Pi devices by MAC address prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi` to exclude them from generic PXE boot.
- Enables a TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Raspberry-Pi clients, allowing any standard x86 machine on the network to PXE-boot into the netboot.xyz menu.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A redundant DNS record ensuring `raphael.home` resolves to `192.168.1.2` at the dnsmasq level.

Any change to these files triggers a `Restart pihole-FTL` handler to reload the configuration.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner service on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This creates a resilient, auto-reconnecting SSH tunnel so that services running on `ai-master` are reachable locally on `pihole:8090`.

### 4. Tailscale — VPN Mesh, Subnet Routing & HTTPS

Tailscale is installed and configured with two key settings:

- **Subnet route advertisement**: `tailscale set --advertise-routes=192.168.1.0/24` — this makes the Pi-hole host a subnet router, allowing any Tailscale-connected device (laptop, phone) to reach the entire `192.168.1.0/24` LAN through the Pi-hole node.
- **Tailscale Serve HTTPS on port 8443**: `tailscale serve --bg --https=8443 http://127.0.0.1:8090` — this exposes the local autossh tunnel (port 8090 → Raphael Web Runner on `ai-master`) as a Tailscale-managed HTTPS endpoint on port **8443**, providing TLS termination and mobile-friendly access (e.g., for Raphael mobile mic access).

### 5. Docker, Docker Compose & Caddy

The playbook installs `docker.io` and `docker-compose` via apt, then prepares the directory structure under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories, owned by user `maynard`). This layout is ready for a Caddy reverse proxy container that will front the `.home` domain services.

### 6. TFTP / PXE Boot Infrastructure

The directory `/opt/infra/pxe` is created and owned by `maynard`. The playbook also downloads Alpine Linux netboot files into this path. Combined with the dnsmasq PXE configuration, this allows any x86 machine on the LAN to network-boot without physical media.

---

## How It All Fits Together

### Deployment Mechanism

Everything is provisioned by a single Ansible playbook (`pihole.yml`) targeting the `pihole` host with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. Installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`).
2. Configures Pi-hole FTL via CLI commands (upstreams, hosts, listening mode, dnsmasq.d loading).
3. Copies dnsmasq drop-in files and notifies a handler to restart `pihole-FTL`.
4. Creates the `/opt/infra` directory tree.
5. Sets up Tailscale subnet routing and HTTPS serving.

### Data Flow Summary

| Flow | Path |
|---|---|
| DNS query from LAN device | Device → `192.168.1.2:53` (Pi-hole FTL) → upstream `1.1.1.1` / `1.0.0.1` |
| DNS query via VPN | Tailscale device → `tailscale0` → Pi-hole FTL (listening on ALL) |
| `.home` domain access | Browser → `192.168.1.2` → Caddy reverse proxy → backend service |
| Raphael Web Runner (local) | `localhost:8090` → autossh tunnel → `ai-master:8090` |
| Raphael Web Runner (remote/HTTPS) | Tailscale device → `:8443` (Tailscale Serve) → `localhost:8090` → autossh → `ai-master` |
| PXE boot (x86 client) | Client DHCP → Pi-hole dnsmasq → TFTP from `/opt/infra/pxe` → netboot.xyz |

### Key Ports

| Port | Service | Notes |
|---|---|---|
| 53 | Pi-hole FTL (DNS) | TCP/UDP, all interfaces |
| 67 | DHCP (dnsmasq) | LAN only |
| 69 | TFTP | PXE boot file delivery |
| 8090 | autossh tunnel | Raphael Web Runner passthrough |
| 8443 | Tailscale Serve | HTTPS front for port 8090 |

### Systemd & Handlers

The primary systemd unit managed is **`pihole-FTL`**, which the playbook restarts via an Ansible handler whenever dnsmasq drop-in files change. This ensures DNS and DHCP configuration stays in sync with the declared state in the playbook.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:13 AM EST.*
