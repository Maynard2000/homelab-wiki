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

**`02-pxe.conf`** — PXE network boot support. This file:

- Classifies DHCP clients by architecture (BIOS x86, EFI x86-64) using `dhcp-match` rules.
- Identifies known Raspberry Pi MAC address prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and tags them as `rpi` to exclude them from generic PXE boot.
- Enables a built-in TFTP server rooted at `/opt/infra/pxe`.
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (EFI) to non-Raspberry-Pi clients that PXE-boot, pointing them back to `192.168.1.2` as the boot server.
- Logs all DHCP activity (`log-dhcp`).

**`05-raphael-dns.conf`** — A single additional DNS record:

```
address=/raphael.home/192.168.1.2
```

Any change to these drop-in files triggers a `Restart pihole-FTL` handler to pick up the new configuration.

### 3. autossh — Persistent SSH Tunnel

An autossh tunnel named **`raphael-tunnel`** is configured to forward port **8090** to the Raphael Web Runner service on `ai-master` (`192.168.1.102`), authenticated as user `maynard`. This creates a persistent, auto-reconnecting SSH tunnel so that Raphael's web interface is reachable locally on `192.168.1.2:8090` even though the actual service runs on a different machine.

### 4. Tailscale — VPN Mesh & HTTPS Serving

Tailscale is installed and configured with two key settings:

- **Subnet routing**: `tailscale set --advertise-routes=192.168.1.0/24` — this makes the Pi-hole host a subnet router, allowing Tailscale VPN clients to reach the entire local network through this box.
- **HTTPS serving**: `tailscale serve --bg --https=8443 http://127.0.0.1:8090` — Tailscale's built-in reverse proxy terminates TLS on port **8443** and forwards traffic to the local autossh tunnel on port 8090. This provides mobile-friendly HTTPS access to Raphael's microphone interface from anywhere on the tailnet.

### 5. Docker, Docker Compose & Caddy

Docker and Docker Compose are installed via `apt`. The playbook creates a directory structure under `/opt/infra/caddy/` (with `data/` and `config/` subdirectories, owned by user `maynard`) to support a Caddy reverse proxy container. Caddy fronts the `.home` domain names registered in Pi-hole's DNS, routing traffic to the correct backend services.

### 6. TFTP / PXE Boot Server

The TFTP server (built into dnsmasq) serves boot files from `/opt/infra/pxe`. The playbook also downloads Alpine Linux netboot images into this directory. Any machine on the network that PXE-boots (excluding Raspberry Pis) receives a netboot.xyz bootloader and can install or boot a network OS.

---

## How It Is Deployed & Wired Together

### Deployment Method

Everything is managed by the Ansible playbook **`pihole.yml`**, which targets the `pihole` host group with `become: true` (root privileges). Secrets are loaded from `../vars/secrets.yml`. The playbook:

1. Installs packages (`autossh`, `docker.io`, `docker-compose`, `tailscale`) via `apt`.
2. Configures Pi-hole FTL settings through CLI commands (`pihole-FTL --config`).
3. Copies dnsmasq drop-in files to `/etc/dnsmasq.d/`.
4. Creates the `/opt/infra/` directory tree.
5. Configures Tailscale routes and serve endpoints.
6. Sets up autossh tunnels.

### Key Ports & Data Flows

| Port | Service | Direction | Purpose |
|---|---|---|---|
| 53 | Pi-hole FTL | Inbound (all interfaces) | DNS resolution for LAN + Tailscale clients |
| 67 | dnsmasq (DHCP) | Inbound | DHCP assignments + PXE boot tags |
| 69 | dnsmasq TFTP | Inbound | PXE boot file delivery |
| 8090 | autossh tunnel | Local → ai-master | Raphael Web Runner proxy |
| 8443 | Tailscale Serve | Inbound (tailnet) | HTTPS access to Raphael mic interface |

### Request Flow Example

A client on the LAN requests `wiki.home`:

1. **DNS query** hits Pi-hole on `192.168.1.2:53`.
2. Pi-hole resolves `wiki.home` → `192.168.1.2` (local DNS record).
3. Client connects to `192.168.1.2` on the appropriate port.
4. **Caddy** (reverse proxy) receives the request and routes it to the correct backend container.

A remote Tailscale user accessing Raphael's microphone:

1. Client connects to the Pi-hole Tailscale node on port **8443** (HTTPS).
2. **Tailscale Serve** terminates TLS and forwards to `127.0.0.1:8090`.
3. **autossh** tunnel carries the traffic over SSH to `ai-master` (`192.168.1.102:8090`).
4. The Raphael Web Runner responds; the response flows back through the same chain.

### Systemd & Handlers

The primary systemd unit is **`pihole-FTL`**, which the playbook restarts via an Ansible handler whenever dnsmasq drop-in files change. This ensures DNS and DHCP configuration stays in sync with the declared state in Git.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:37 UTC.*
