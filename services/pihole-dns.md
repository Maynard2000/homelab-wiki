# Pi-hole DNS & Network Services

Pi-hole is the homelab's front door for DNS resolution, network boot, and reverse-proxy traffic. It runs on a Raspberry Pi 4 at `pihole` (`192.168.1.2`) and is fully provisioned by the Ansible playbook `pihole.yml`.

---

## Hardware Platform

| Attribute | Value |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| CPU | Cortex-A72, 4 cores @ 1500 MHz (aarch64) |
| Storage | 29.7 GB MMC (`mmcblk0`) + 2 GB zram |
| Network | `eth0` — 1000 Mb/s, `bcmgenet` |
| Hostname / IP | `pihole` (`192.168.1.2`) |

The Wi-Fi radio (`wlan0`, `brcmfmac`, MAC `dc:a6:32:4d:53:a5`) is present but administratively down. All networking runs over the onboard gigabit Ethernet port.

---

## What Is Installed & Configured

The Ansible playbook `pihole.yml` provisions the following stack:

| Component | Purpose |
|---|---|
| **Pi-hole v6 (FTL)** | Network-wide DNS sinkhole & resolver |
| **Dnsmasq drop-ins** | PXE boot support, custom DNS records |
| **autossh** | Persistent SSH tunnel to `ai-master` |
| **Docker / Docker Compose** | Container runtime for Caddy |
| **Tailscale** | VPN mesh networking |
| **Caddy** | Reverse proxy (`/opt/infra/caddy`) |
| **TFTP server** | PXE boot file delivery (`/opt/infra/pxe`) |

---

## Service-by-Service Breakdown

### 1. Pi-hole v6 — DNS Sinkhole & Upstream Resolution

Pi-hole's FTL engine is the primary DNS resolver for the `192.168.1.0/24` network. It listens on **port 53** (UDP/TCP) via the systemd unit `pihole-FTL.service`.

**Upstream resolvers** (configured via `pihole-FTL --config dns.upstreams`):

- **1.1.1.1** (Cloudflare)
- **1.0.0.1** (Cloudflare secondary)

**Five local DNS entries** all resolve to `192.168.1.2` (configured via `pihole-FTL --config dns.hosts`):

- `pihole.home`
- `jellyfin.home`
- `immich.home`
- `raphael.home`
- `wiki.home`

These entries let any device on the LAN reach the homelab's services by friendly hostname without manual `/etc/hosts` edits.

### 2. Dnsmasq Drop-In Files

Pi-hole v6 loads custom configuration from `/etc/dnsmasq.d/` (enabled via `pihole-FTL --config misc.etc_dnsmasq_d true`). Two drop-in files are deployed:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`client-arch 0`) and UEFI x86-64 (`client-arch 7, 9`) clients
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from generic boot
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI) to non-Pi clients
- Logs DHCP activity (`log-dhcp`)

**`05-raphael-dns.conf`** — Additional DNS record:

- Maps `raphael.home` to `192.168.1.2`

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker Compose stack under `/opt/infra/caddy/`. It listens on **port 80** via `caddy.service` and acts as the homelab's reverse proxy, routing HTTP traffic to backend services. Configuration and TLS data live in `/opt/infra/caddy/config` and `/opt/infra/caddy/data`.

### 4. autossh — Persistent SSH Tunnel

An `autossh` tunnel named **`raphael-tunnel`** maintains a persistent SSH connection to `ai-master` (`192.168.1.102`) as user `maynard`, forwarding **port 8090**. This exposes the Raphael Web Runner service through the Pi-hole node.

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide WireGuard-based mesh VPN access, allowing remote devices to reach the homelab without port forwarding.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server (enabled via dnsmasq's `enable-tftp` directive) serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images into this directory for network-booting new machines.

---

## How It's Wired Together

### Deployment Flow

1. **Ansible playbook** `pihole.yml` targets `hosts: pihole` with `become: true` (root)
2. Secrets are loaded from `../vars/secrets.yml`
3. Key variables: `pihole_ip` (`192.168.1.2`), `family_apps_ip` (`192.168.1.10`), `ai_master_ip` (`192.168.1.102`), `tunnel_user` (`maynard`)

### Port Map

| Service | Port | Protocol |
|---|---|---|
| Pi-hole FTL | 53 | UDP/TCP |
| Caddy | 80 | HTTP |
| autossh tunnel | 8090 | TCP (forwarded) |
| TFTP | 69 | UDP |

### Data Flow

1. **DNS queries** from LAN devices hit Pi-hole on port 53 → blocked if on ad-list, otherwise forwarded to Cloudflare upstreams
2. **Local hostnames** (`*.home`) resolve directly to `192.168.1.2`
3. **HTTP traffic** to `*.home` hits Caddy on port 80 → reverse-proxied to appropriate backend
4. **PXE boot requests** from new machines are matched by dnsmasq → TFTP serves netboot.xyz images from `/opt/infra/pxe`
5. **Raphael tunnel** keeps port 8090 open to `ai-master` via autossh

### Directory Structure

All owned by user `maynard`:

- `/opt/infra/` — root of infrastructure files
- `/opt/infra/caddy/` — Caddy stack (with `data/` and `config/` subdirs)
- `/opt/infra/pxe/` — PXE boot images

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole is the homelab's DNS server. |
| **PXE** | Preboot Execution Environment | Lets machines boot from the network without a local OS or USB drive. The TFTP server + dnsmasq config enables this. |
| **TFTP** | Trivial File Transfer Protocol | Simple UDP file transfer used exclusively for PXE boot file delivery (no authentication, minimal overhead). |
| **FTL** | Fast Traffic Layer | Pi-hole v6's core engine — handles DNS resolution, ad blocking, and query logging in a single binary.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:04 AM EST.*
