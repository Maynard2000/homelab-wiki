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

The playbook also enables Pi-hole v6's loading of `/etc/dnsmasq.d/` drop-in files (`pihole-FTL --config misc.etc_dnsmasq_d true`), which is how custom dnsmasq configuration is layered on top of Pi-hole.

### 2. Dnsmasq Drop-in Files

Two drop-in files are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot support:

- Matches BIOS (`option:client-arch,0`) and EFI x86_64 (`option:client-arch,7` and `9`) clients.
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) and tags them `rpi` to exclude them from generic PXE boot.
- Enables TFTP with root at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-RPi clients from `192.168.1.2`.

**`05-raphael-dns.conf`** — Additional DNS record:

- Maps `raphael.home` → `192.168.1.2`.

Changes to these files trigger a `pihole-FTL` restart via an Ansible handler.

### 3. Caddy — Reverse Proxy

Caddy runs as a Docker container managed by Docker Compose. Its configuration and data live under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories). It listens on **port 80** via the systemd unit `caddy.service`. Caddy acts as the homelab's reverse proxy, routing inbound HTTP traffic to the appropriate backend services.

### 4. autossh — Persistent SSH Tunnel

An `autossh` tunnel named `raphael-tunnel` maintains a persistent SSH connection to `ai-master` (`192.168.1.102`) as user `maynard`. It forwards **port 8090**, exposing the Raphael Web Runner running on `ai-master` through the Pi-hole node.

### 5. Tailscale — VPN Mesh

Tailscale is installed to provide WireGuard-based mesh VPN connectivity, allowing the Pi-hole node to participate in the homelab's private network overlay.

### 6. TFTP Server — PXE Boot Delivery

The TFTP server (enabled via dnsmasq's `enable-tftp` directive) serves boot files from `/opt/infra/pxe`. The playbook downloads Alpine Linux netboot images to support bare-metal provisioning of new nodes.

---

## How It's Wired Together

### Deployment Flow

The entire stack is deployed via a single Ansible playbook:

```
homelab-iac/playbooks/pihole.yml
```

Key deployment steps in order:

1. **Install packages** — `autossh`, `docker.io`, `docker-compose`, `tailscale` via `apt`.
2. **Enable dnsmasq.d loading** in Pi-hole v6.
3. **Configure upstreams** — Cloudflare DNS servers.
4. **Configure local DNS hosts** — five `.home` records.
5. **Deploy dnsmasq drop-ins** — PXE and Raphael DNS configs.
6. **Create directory structure** — `/opt/infra/{caddy,pxe}` owned by `maynard`.
7. **Download PXE boot images** — Alpine Linux netboot files.
8. **Set up Caddy, autossh tunnels, and Tailscale**.

### Port & Data Flow Summary

| Service | Port | Protocol |
|---|---|---|
| Pi-hole FTL | 53 | UDP/TCP (DNS) |
| Caddy | 80 | HTTP (reverse proxy) |
| autossh tunnel | 8090 | TCP (SSH forward) |
| TFTP | 69 | UDP (PXE boot) |

### Key Variables

| Variable | Value |
|---|---|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### Roles (from `profile_infra.yaml`)

Pi-hole is defined with three roles: **dns-sinkhole**, **reverse-proxy**, and **pxe-boot-server**. All three are confirmed as detected/running on the host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **DNS** | Domain Name System | Translates human-readable names (e.g., `wiki.home`) to IP addresses. Pi-hole is the homelab's DNS server. |
| **FTL** | Forked The Lightning | Pi-hole v6's core engine — handles DNS resolution, query logging, and ad blocking in a single binary.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:26 PM EST.*
