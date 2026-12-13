# Compute Node: pihole

## 1. Purpose & Architecture

The `pihole` node is the homelab's **network infrastructure gateway**, serving three defined roles with zero drift between intent and reality:

| Role | Function |
|------|----------|
| `dns-sinkhole` | Ad-blocking DNS via Pi-hole FTL |
| `reverse-proxy` | HTTP routing via Caddy |
| `pxe-boot-server` | Network boot for bare-metal provisioning |

The node runs as a **native service host** (not containerized for core services), with Docker available for auxiliary workloads. It sits at `192.168.1.2` and acts as the primary DNS resolver for the entire lab, forwarding upstream to Cloudflare (`1.1.1.1`, `1.0.0.1`).

Architecture is straightforward: Pi-hole FTL handles DNS on port 53, Caddy handles HTTP on port 80, and dnsmasq drop-in configs extend Pi-hole's built-in dnsmasq for PXE boot and custom DNS records. An autossh tunnel provides access to the Raphael web runner on `ai-master`.

**Status:** `active` — defined, detected, and future states all align. Drift: **none**.

---

## 2. Configuration & Components

### DNS Configuration

Pi-hole v6 is configured via CLI (`pihole-FTL --config`) rather than legacy config files:

- **Upstream DNS:** `1.1.1.1`, `1.0.0.1`
- **Local DNS hosts** (all resolve to `192.168.1.2`):

| FQDN | Purpose |
|------|---------|
| `pihole.home` | This node |
| `jellyfin.home` | Media server |
| `immich.home` | Photo management |
| `raphael.home` | AI/RAG interface |
| `wiki.home` | Knowledge base |

Pi-hole v6's `/etc/dnsmasq.d` loading is explicitly enabled via `misc.etc_dnsmasq_d true`.

### dnsmasq Drop-in Files

Two custom configs are deployed to `/etc/dnsmasq.d/`:

**`02-pxe.conf`** — PXE boot server configuration:
- Matches BIOS (arch 0) and EFI x86_64 (arch 7, 9) clients
- Identifies Raspberry Pi devices by MAC prefix (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) and excludes them from x86 PXE boot
- Enables TFTP with root at `/opt/infra/pxe`
- Serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI)

**`05-raphael-dns.conf`** — Custom DNS override:
- `address=/raphael.home/{{ pihole_ip }}`

### Directory Structure

```
/opt/infra/
├── caddy/
│   ├── data/
│   └── config/
└── pxe/
```

All owned by user `maynard`.

### Services

| Service | Port | Unit | State |
|---------|------|------|-------|
| pihole-FTL | 53 | `pihole-FTL.service` | enabled/running |
| caddy | 80 | `caddy.service` | enabled/running |

### Installed Packages

- `autossh` — persistent SSH tunnel management
- `docker.io` / `docker-compose` — container runtime
- `tailscale` — mesh VPN connectivity

---

## 3. Deployment & Wiring

### Ansible Playbook

The node is configured by `pihole.yml`, targeting `hosts: pihole` with `become: true`. It loads secrets from `../vars/secrets.yml`.

**Key variables:**

| Variable | Value |
|----------|-------|
| `pihole_ip` | `192.168.1.2` |
| `family_apps_ip` | `192.168.1.10` |
| `ai_master_ip` | `192.168.1.102` |
| `tunnel_user` | `maynard` |

### SSH Tunnels

An autossh tunnel named `raphael-tunnel` forwards port **8090** to the Raphael Web Runner on `ai-master` (`192.168.1.102`).

### Port Summary

| Port | Service | Protocol |
|------|---------|----------|
| 53 | pihole-FTL | DNS (TCP/UDP) |
| 80 | caddy | HTTP |
| 69 | dnsmasq TFTP | PXE boot |
| 8090 | autossh tunnel | SSH forward |

### Drift Detection

The `profile_infra.yaml` schema tracks three states — `defined` (operator intent), `detected` (machine reality), and `future` (planned). The pihole node shows **zero drift**: all defined services are detected running, and no future services are planned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses |
| **PXE** | Preboot Execution Environment — allows computers to boot from the network instead of a local disk |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE clients to download boot images |
| **FTL** | Fast Timeout Logic — Pi-hole's core DNS engine that replaces dnsmasq in v5+ |
| **dnsmasq** | Lightweight DNS/DHCP server; Pi-hole embeds it for DHCP and advanced DNS options |
| **UEFI / EFI** | Unified Extensible Firmware Interface — modern replacement for BIOS; arch codes 7 and 9 identify x86_64 UEFI clients |
| **BIOS** | Basic Input/Output System — legacy firmware interface; arch code 0 identifies BIOS clients |
| **autossh** | Tool that maintains a persistent SSH tunnel, automatically reconnecting on failure |
| **Caddy** | Web server / reverse proxy that handles HTTP routing and TLS termination |
| **Drift** | Discrepancy between declared configuration (`defined`) and actual running state (`detected`) |
| **Sinkhole** | DNS technique where blocked domains resolve to a dead address, preventing ad/tracker connections |
| **MAC prefix** | First half of a MAC address identifying the hardware manufacturer; used here to distinguish Raspberry Pi devices |
| **netboot.xyz** | Project providing network-bootable images for OS installation without physical media |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:33 PM EST.*
