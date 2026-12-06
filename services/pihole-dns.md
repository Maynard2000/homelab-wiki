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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including `tailscale0`, so that VPN clients can reach DNS through the mesh:

```
pihole-FTL --config dns.listeningMode ALL
```

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed to `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. This file:

- Matches client architectures (BIOS x86, EFI x86_64) via DHCP option 67.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi` to exclude them from generic PXE boot.
- Enables a TFTP server rooted at `/opt/infra/pxe` with a "Raspberry Pi Boot" prompt.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients, pointing them back to `192.168.1.2`.

**`05-raphael-dns.conf`** — A single address override:

```
address=/raphael.home/192.168.1.2
```

Any change to these files triggers a `pihole-FTL` restart via the Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named `raphael-tunnel` is configured to forward port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`), authenticating as user `maynard`. This creates a stable local endpoint at `127.0.0.1:8090` on the Pi-hole host.

### 4. Tailscale — VPN Mesh, Subnet Routing & HTTPS

Tailscale serves three roles on this host:

| Role | Command |
|---|---|
| **Subnet router** | `tailscale set --advertise-routes=192.168.1.0/24` — makes the entire LAN reachable over the tailnet |
| **HTTPS serve** | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` — exposes the Raphael tunnel on port 8443 with TLS |
| **DNS listener** | FTL listens on `tailscale0` so VPN peers can resolve names |

### 5. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed via `apt`. The playbook creates the directory tree under `/opt/infra/caddy` (with `data/` and `config/` subdirectories, owned by `maynard`) to support a Caddy reverse proxy container. Caddy fronts the `.home` service names so that `jellyfin.home`, `immich.home`, `raphael.home`, and `wiki.home` all resolve to `192.168.1.2` and are routed to their respective backends.

### 6. TFTP / PXE — Network Boot Infrastructure

The directory `/opt/infra/pxe` is created and owned by `maynard`. Combined with the `02-pxe.conf` dnsmasq drop-in, this enables netboot.xyz delivery to any BIOS or EFI machine that PXE-boots on the LAN.

---

## How It Is Deployed & Wired Together

### Deployment Mechanism

Everything is managed by the Ansible playbook **`pihole.yml`**, targeting `hosts: pihole` with `become: true`. It pulls secrets from `../vars/secrets.yml` and uses these key variables:

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Task Flow

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable dnsmasq.d loading** — `pihole-FTL --config misc.etc_dnsmasq_d true`.
3. **Set upstream DNS** — `pihole-FTL --config dns.upstreams`.
4. **Set local DNS hosts** — `pihole-FTL --config dns.hosts`.
5. **Deploy dnsmasq drop-ins** — copy `02-pxe.conf` and `05-raphael-dns.conf` to `/etc/dnsmasq.d/`, notify handler to restart `pihole-FTL`.
6. **Create directory structure** — `/opt/infra`, `/opt/infra/caddy/{data,config}`, `/opt/infra/pxe`.
7. **Configure listening mode** — `pihole-FTL --config dns.listeningMode ALL`.
8. **Advertise subnet route** — `tailscale set --advertise-routes=192.168.1.0/24`.
9. **Serve HTTPS** — `tailscale serve --bg --https=8443 http://127.0.0.1:8090`.

### Data Flow Summary

```
LAN Client (192.168.1.x)
  │
  ├─ DNS query ──► Pi-hole FTL (:53, all interfaces)
  │                   ├─ Local records (.home names → 192.168.1.2)
  │                   ├─ Blocklists (sinkhole)
  │                   └─ Upstream → 1.1.1.1 / 1.0.0.1
  │
  ├─ HTTP(S) to .home names ──► Caddy reverse proxy (:80/:443)
  │                               └─ routes to jellyfin, immich, wiki, raphael backends
  │
  ├─ PXE boot ──► TFTP (:69, /opt/infra/pxe)
  │                 └─ netboot.xyz.kpxe / .efi
  │
  └─ DHCP ──► Pi-hole DHCP (architecture matching, RPi exclusion)

Tailscale Peer (remote)
  │
  ├─ DNS ──► Pi-hole FTL via tailscale0
  ├─ HTTPS :8443 ──► Tailscale Serve ──► 127.0.0.1:8090
  │                                        └─ autossh tunnel ──► ai-master (192.168.1.102)
  └─ LAN access ──► subnet route 192.168.1.0/24 advertised via Tailscale
```

### Systemd & Ports

| Service | Systemd Unit | Key Ports |
|---

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:13 UTC.*
