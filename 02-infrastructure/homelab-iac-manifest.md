# Homelab Infrastructure-as-Code, Networking & Services

## 1. Purpose & Architecture

The `homelab-iac` repository is the **single source of truth** for every node, service, DNS record, and reverse-proxy route in the homelab. All state is declared in Ansible inventories, playbooks, and helper scripts, committed to Git, then executed—enforcing reproducible, auditable infrastructure.

The architecture is an **asymmetric 3-tier AI pipeline** orchestrated from a dedicated control plane:

- **Control Plane (`ai-master`):** Lightweight Python/FastAPI routing (`~/lab-runner/web.py` on `:8090`), tool registries, and state management. Never hosts model weights or vector databases.
- **Tier-0 Sensory & Memory Hub (`orin-nano`):** STT (`:8001`), TTS (`:8880`), and RAG vector search (`:8002` / Qdrant `:6333`).
- **Tier-1 Fast Tactician (`z170n`):** Rapid coding and tool-calling loops on discrete GPU VRAM (`Qwen2.5-Coder-14B` on `:8080`).
- **Tier-2 Deep Strategist (`agx-orin`):** Complex multi-file reasoning and architecture diagnostics (`Qwen2.5-32B` on `:8080`).
- **Edge & Gateway (`pihole`):** DNS, DHCP, PXE/TFTP, Caddy reverse proxy, and Tailscale HTTPS gateway.

All nodes sit on a **flat Layer 2 subnet** (`192.168.1.0/24`) with static DHCP reservations. The Goalake 9-port switch (8× 2.5GbE + 1× 10GbE SFP+) connects everything; its VLAN toggle must remain **OFF** (`DIR-004`).

---

## 2. Configuration & Components

### Inventory & Node Registry

The inventory is organized into Ansible groups mapping to node roles. Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` (`DIR-006`).

| Node / Role | Hostname (`IP`) | Key Services |
|:--|:--|:--|
| Control Plane | `ai-master` (`192.168.1.20`) | FastAPI `:8090`, Ansible controller |
| Sensory & RAG Hub | `orin-nano` (`192.168.1.41`) | STT `:8001`, TTS `:8880`, Qdrant `:6333` |
| Tier-1 Fast Tactician | `z170n` (`192.168.1.40`) | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.42`) | `llama-server` `:8080` (32B), Vision `:8082` |
| Edge / DNS / PXE | `pihole` (`192.168.1.2`) | Pi-hole FTL, Caddy, Tailscale, TFTP |
| CI / Sandbox | `sandbox` (`192.168.1.22`) | `--check --diff` staging target |
| Diskless Worker | `appliance` (`192.168.1.21`) | PXE-booted Alpine, `distcc` |
| Diskless Worker | `worker-01` (`192.168.1.70`) | PXE-booted Alpine worker |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) are managed through a **strict ownership chain**:

- `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`.
- `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `docker-compose.yml` on `pihole`.
- **Never** add DNS host or Caddyfile tasks to `playbooks/pihole.yml`—this prevents drift and duplicate route blocks.

All internal domains (`raphael.home`, `wiki.home`, `kanban.home`, `jellyfin.home`, `immich.home`, etc.) resolve to `pihole` (`192.168.1.2`) via split-DNS, then Caddy reverse-proxies to the correct backend. External access routes through **Cloudflare Tunnel + Cloudflare Access** with service tokens.

### Caddy & Tailscale Invariants

- Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- The `cluster_health.py` tool monitors Tailscale health on `pihole` and sends push alerts if the subnet route drops.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole FTL, DHCP reservations, PXE/TFTP, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render & push DNS/DHCP/hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, Docker Compose, Cloudflare tunnel |
| `deploy-agent-harness.yml` | Workers | Deploy agent harness to diskless nodes |

### Pi-hole Service Details

The `pihole.yml` playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It configures:

- **Static DHCP reservations** for all cluster nodes (MAC → IP mappings via `pihole-FTL --config dhcp.hosts`).
- **Upstream DNS** to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **PXE/TFTP** via `dnsmasq.d` drop-in (`02-pxe.conf`) supporting BIOS and UEFI x86_64 netboot (`netboot.xyz.kpxe` / `.efi`) plus Raspberry Pi boot detection.
- **Autossh tunnel** forwarding `:8090` from `pihole` to `ai-master` for remote Raphael access.

### Sandbox & Appliance Notes

- `sandbox-pi` (`192.168.1.99`): ARM64—always verify container images support `linux/arm64`. Use `ansible_connection: ssh` (never `local`).
- `appliance-pi` (`192.168.1.167`): Alpine Linux with `apk` + OpenRC (no `systemd`). Use `community.general.apk` and `ansible.builtin.service` modules.

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks across all inventory nodes using a thread pool (8 workers). It reads `inventory.json` for node addresses and flags Tailscale route failures on `pihole` with immediate push notifications.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring servers, networks, and services in version-controlled files rather than manual configuration. |
| **STT** | Speech-to-Text—converting voice audio into written text (handled by `faster-whisper` on `orin-nano`). |
| **TTS** | Text-to-Speech

---
*Curated by Raphael from Git + RAG on 2026-12-23 04:08 PM EST.*
