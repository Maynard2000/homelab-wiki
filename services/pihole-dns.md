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

Two drop-in files are deployed into `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — Enables PXE network booting for x86 machines on the LAN. It:

- Classifies clients by architecture (BIOS, EFI x86_64) using `dhcp-match` on `option:client-arch`.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them `rpi` so they are excluded from generic PXE boot.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) to non-RPi clients via `dhcp-boot`.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — Adds a redundant dnsmasq-level DNS record:

```
address=/raphael.home/192.168.1.2
```

Any change to these files triggers a `Restart pihole-FTL` handler via systemd.

### 3. Autossh — Persistent Tunnel to ai-master

An `autossh` tunnel named **`raphael-tunnel`** is configured to forward port **8090** on the Pi-hole host to the Raphael Web Runner service on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This makes the remote service available locally at `127.0.0.1:8090`.

### 4. Tailscale — VPN Mesh, Subnet Routing & HTTPS

Tailscale is installed and configured with two key settings:

| Setting | Command | Effect |
|---|---|---|
| Subnet route advertisement | `tailscale set --advertise-routes=192.168.1.0/24` | Makes the entire LAN reachable through this node from any Tailscale peer |
| HTTPS serve on :8443 | `tailscale serve --bg --https=8443 http://127.0.0.1:8090` | Exposes the Raphael tunnel (localhost:8090) over HTTPS on port 8443 for mobile microphone access |

### 5. Docker & Caddy — Reverse Proxy

Docker and Docker Compose are installed. The playbook creates the directory tree under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories, owned by `maynard`) to support a Caddy reverse proxy container. The Caddyfile and compose definition are managed outside the truncated portion of the playbook but the scaffolding is in place.

### 6. TFTP / PXE Boot Server

The TFTP server (built into dnsmasq) serves boot files from `/opt/infra/pxe`. The playbook downloads an Alpine Linux netboot image into this directory to support infrastructure provisioning of new machines.

---

## How It All Wires Together

### Deployment Flow

The entire stack is provisioned by a single Ansible playbook (`pihole.yml`) targeting the `piole` host with `become: true` (root). Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. **Installs packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via apt.
2. **Configures Pi-hole FTL** — Sets upstreams, local DNS hosts, listening mode, and enables `/etc/dnsmasq.d` loading via `pihole-FTL --config` CLI calls.
3. **Deploys dnsmasq drop-ins** — Copies `02-pxe.conf` and `05-raphael-dns.conf` into `/etc/dnsmasq.d/`, then restarts `pihole-FTL` via a systemd handler.
4. **Creates directory structure** — Ensures `/opt/infra/{caddy,caddy/data,caddy/config,pxe}` exist with correct ownership.
5. **Configures networking** — Sets up Tailscale subnet routing and HTTPS serve, and prepares the autossh tunnel definition.

### Data Flow Diagram

```
LAN Client (192.168.1.x)
  │
  ├─ DNS query ──────────► Pi-hole FTL (:53, all interfaces)
  │                           ├─ Blocked? → NXDOMAIN
  │                           ├─ Local record? → 192.168.1.2
  │                           └─ Forward → 1.1.1.1 / 1.0.0.1
  │
  ├─ HTTP(S) to *.home ──► Caddy reverse proxy (:80/:443)
  │                           └─ Proxies to backend services
  │
  ├─ DHCP/PXE boot ──────► dnsmasq DHCP + TFTP (:69)
  │                           └─ netboot.xyz for x86 clients
  │
Tailscale Peer (remote)
  │
  ├─ DNS query ──────────► Pi-hole FTL (via tailscale0)
  ├─ HTTPS :8443 ────────► Tailscale Serve → localhost:8090
  │                           └─ autossh tunnel → ai-master:8090
  └─ LAN access ─────────► Subnet route 192.168.1.0/24
```

### Key Ports

| Port | Service | Protocol |
|---|---|---|
| 53 | Pi-hole FTL (DNS) | UDP/TCP |
| 67/68 | dnsmasq (DHCP) | UDP |
| 69 | TFTP (PXE boot) | UDP |
| 8090 | Raphael tunnel (local) | TCP |
| 8443 | Tailscale Serve (HTTPS) | TCP |

### Systemd Units

The primary systemd unit managed by the playbook is **`pihole-FTL`**, which is restarted whenever dnsmasq drop-in files change. This single service encompasses both DNS resolution and DHCP/TFTP functionality in Pi-hole v6's integrated architecture.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:46 AM EST.*
