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

Pi-hole is also configured to load custom configuration from `/etc/dnsmasq.d/` (`misc.etc_dnsmasq_d true`) and to listen on **all interfaces**, including the Tailscale interface (`dns.listeningMode ALL`), so VPN-connected devices can also use it as their resolver.

### 2. Dnsmasq Drop-ins — PXE Boot & Custom DNS

Two drop-in files are deployed into `/etc/dnsmasq.d/` by the playbook:

**`02-pxe.conf`** — PXE network boot support. It classifies DHCP clients by architecture (BIOS, EFI x86-64) and by MAC address prefix (known Raspberry Pi MACs are tagged `rpi`). Non-Pi clients matching BIOS or EFI tags are directed to boot via **netboot.xyz** (`netboot.xyz.kpxe` / `netboot.xyz.efi`). The file also enables a built-in TFTP server rooted at `/opt/infra/pxe` and configures a PXE prompt ("Raspberry Pi Boot") for Pi-specific boot flows. DHCP logging is enabled.

**`05-raphael-dns.conf`** — A single-line DNS override mapping `raphael.home` to `192.168.1.2` at the dnsmasq level, reinforcing the FTL host record.

Any change to these files triggers a `pihole-FTL` restart via an Ansible handler.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the **Raphael Web Runner** service on `ai-master` (`192.168.1.102`). The tunnel runs under the `maynard` user account. This makes the Raphael application accessible locally on the Pi at `127.0.0.1:8090`.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured with two key settings:

- **Subnet routing**: The playbook advertises the `192.168.1.0/24` route over Tailscale (`tailscale set --advertise-routes=192.168.1.0/24`), allowing remote VPN clients to reach every device on the local network through this Pi.
- **Tailscale Serve**: HTTPS is enabled on port **8443**, proxying to `http://127.0.0.1:8090` — the local autossh tunnel endpoint. This provides secure, certificate-backed HTTPS access to the Raphael mobile microphone interface from anywhere on the tailnet.

### 5. Caddy — Reverse Proxy

Docker and Docker Compose are installed, and the directory structure under `/opt/infra/caddy` (with `data` and `config` subdirectories) is prepared for a Caddy reverse proxy deployment. Caddy fronts the `.home` domain names, routing traffic from the Pi-hole IP to the appropriate backend services.

### 6. TFTP / PXE Boot Infrastructure

The directory `/opt/infra/pxe` is created and owned by `maynard`. Combined with the dnsmasq PXE configuration, this serves as the TFTP root for network-booting new machines. The playbook also downloads Alpine Linux netboot files into this tree.

---

## How It's Deployed & Wired Together

### Deployment Mechanism

Everything is provisioned by the Ansible playbook **`pihole.yml`**, targeting the `pihole` host with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. Installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) via `apt`.
2. Configures Pi-hole FTL settings via CLI commands (`pihole-FTL --config`).
3. Copies dnsmasq drop-in files to `/etc/dnsmasq.d/`.
4. Creates the `/opt/infra` directory tree.
5. Configures Tailscale routes and serve endpoints.
6. Sets up autossh tunnel definitions.

### Data Flow Summary

```
Client Device (192.168.1.x)
  │
  ├─ DNS query ──► Pi-hole FTL (:53, all interfaces)
  │                   ├─ Local records (.home → 192.168.1.2)
  │                   ├─ Ad/block lists
  │                   └─ Upstream ──► 1.1.1.1 / 1.0.0.1
  │
  ├─ DHCP request ──► Pi-hole DHCP
  │                     └─ PXE boot ──► TFTP (:69, /opt/infra/pxe)
  │
  └─ HTTP(S) to .home ──► Caddy reverse proxy (:80/:443)
                            └─ Backend services

Remote VPN Client
  │
  └─ Tailscale ──► Pi-hole (subnet route 192.168.1.0/24)
                   └─ Tailscale Serve (:8443 HTTPS)
                        └─ 127.0.0.1:8090 (autossh tunnel)
                             └─ ai-master:8090 (Raphael Web Runner)
```

### Key Ports

| Port | Service | Notes |
|---|---|---|
| 53 | Pi-hole FTL DNS | All interfaces, including `tailscale0` |
| 69 | TFTP | PXE boot files from `/opt/infra/pxe` |
| 8090 | autossh tunnel | Local forward to `ai-master` Raphael runner |
| 8443 | Tailscale Serve | HTTPS endpoint proxying to `:8090` |

### Systemd Unit

The primary service unit is **`pihole-FTL`**, managed by systemd. The Ansible handler restarts it whenever dnsmasq drop-in files change.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:15 UTC.*
