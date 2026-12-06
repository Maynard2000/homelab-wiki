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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including `tailscale0`, so that VPN clients can reach the DNS resolver remotely:

```
pihole-FTL --config dns.listeningMode ALL
```

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed into `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — Enables PXE (Preboot eXecution Environment) boot support. It classifies DHCP clients by architecture (BIOS, EFI x86-64) and by MAC address prefix to distinguish Raspberry Pi devices from standard PCs. Known Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged as `rpi` and excluded from generic netboot. Non-Pi clients receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (EFI) via TFTP from `/opt/infra/pxe`. DHCP logging is enabled for troubleshooting.

**`05-raphael-dns.conf`** — Adds a redundant dnsmasq-level DNS record mapping `raphael.home` to `192.168.1.2`, ensuring resolution even if the Pi-hole FTL host-record cache is cold.

Any change to these files triggers a `pihole-FTL` restart via an Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner service on `ai-master` (`192.168.1.102`), authenticating as user `maynard`. This creates a resilient, auto-reconnecting SSH tunnel so that Raphael's web interface is reachable locally on the Pi even though the actual application runs on a different host.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured with two key settings:

- **Subnet routing**: The Pi advertises the `192.168.1.0/24` route over Tailscale (`tailscale set --advertise-routes=192.168.1.0/24`), allowing remote VPN peers to reach every device on the local network through this Pi as an exit node.
- **Tailscale Serve**: HTTPS is enabled on port **8443**, proxying to `http://127.0.0.1:8090` — the local end of the autossh tunnel. This provides secure, certificate-managed HTTPS access to the Raphael mobile microphone interface from any Tailscale-connected device without exposing ports on the router.

### 5. Docker, Docker Compose & Caddy

Docker and Docker Compose are installed via `apt`. The playbook prepares the directory tree under `/opt/infra/caddy` (with `data/` and `config/` subdirectories, owned by user `maynard`) for a Caddy reverse proxy container. Caddy fronts the `.home` domain names, routing traffic from port 80/443 to the appropriate backend services (Jellyfin, Immich, Pi-hole admin, wiki, etc.).

### 6. TFTP / PXE Boot Server

The TFTP root is set to `/opt/infra/pxe` (created by the playbook, owned by `maynard`). The playbook also downloads Alpine Linux netboot files into this directory. Combined with the dnsmasq PXE configuration, any x86 machine on the network that PXE-boots will receive a netboot.xyz loader and can install or boot a rescue OS without physical media.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook **`pihole.yml`**, which targets the `pihole` host group with `become: true` (root privileges). Secrets (SSH keys, credentials) are loaded from `../vars/secrets.yml`. The playbook is idempotent — configuration commands use `changed_when` guards to avoid unnecessary restarts.

### Data Flow Summary

```
Client Device (192.168.1.x)
  │
  ├─ DNS query ──► Pi-hole FTL (:53, all interfaces)
  │                   ├─ Local records (.home → 192.168.1.2)
  │                   ├─ Blocklist filtering
  │                   └─ Upstream: 1.1.1.1 / 1.0.0.1
  │
  ├─ HTTP(S) to .home ──► Caddy reverse proxy (:80/:443)
  │                          └─ Routes to backend containers
  │
  ├─ DHCP request ──► Pi-hole DHCP (dnsmasq)
  │                      └─ PXE boot files via TFTP (/opt/infra/pxe)
  │
  └─ Tailscale VPN peer
       ├─ Subnet route 192.168.1.0/24 via Pi-hole
       └─ HTTPS :8443 ──► Tailscale Serve ──► 127.0.0.1:8090
                                                  └─ autossh tunnel ──► ai-master:8090
```

### Key Ports

| Port | Service | Protocol | Notes |
|---|---|---|---|
| 53 | Pi-hole FTL | UDP/TCP | DNS resolution, all interfaces |
| 67/68 | dnsmasq (DHCP) | UDP | DHCP + PXE boot |
| 69 | TFTP | UDP | PXE file delivery |
| 8090 | autossh tunnel | TCP | Forwarded to ai-master Raphael |
| 8443 | Tailscale Serve | HTTPS | External HTTPS → local 8090 |

### Systemd & Handlers

The primary systemd unit is **`pihole-FTL`**, which the playbook restarts via a handler whenever dnsmasq drop-in files change. Tailscale runs as its own systemd service (`tailscaled`). The autossh tunnel and Docker containers are managed separately but rely on the directory structure and packages provisioned by this playbook.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:18 UTC.*
