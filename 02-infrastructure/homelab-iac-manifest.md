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
| Control Plane | `ai-master` | FastAPI `:8090`, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | STT `:8001`, TTS `:8880`, RAG `:8002`, Qdrant `:6333` |
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080` (32B), Vision `:8082` |
| Edge / DNS / Gateway | `pihole` | Pi-hole FTL, Caddy, Tailscale, PXE/TFTP |
| CI / Staging Sandbox | `sandbox-pi` | `--check --diff` staging, smoke tests |
| Diskless PXE Worker | `appliance-pi` | Alpine Linux, `distcc`, disposable |

### DNS & Reverse-Proxy Ownership

DNS and DHCP records are owned by **one pipeline only**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. This is the sole writer of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` on `pihole`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks.

Caddy configuration lives at `/opt/infra/caddy/Caddyfile` on `pihole`, owned exclusively by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent.

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, dnsmasq drop-ins, PXE/TFTP, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render & push DNS/DHCP from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose for Caddy |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection (idempotent) |

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` reads `inventory.json`, fans out parallel health checks (8 threads), and returns per-node status. It includes a **Tailscale alert**: if `pihole` reports `tailscale: unhealthy`, a push notification fires warning that the `192.168.1.0/24` subnet route has dropped.

---

## 3. Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:--|:--|:--|
| `ai-master` | `8090` | FastAPI/Uvicorn web runner |
| `orin-nano` | `8001` | `faster-whisper` STT |
| `orin-nano` | `8880` | `Kokoro-82M` TTS |
| `orin-nano` | `8002` | RAG embedding server |
| `orin-nano` | `6333` | Qdrant vector DB |
| `z170n` | `8080` | `llama-server` (14B) |
| `agx-orin` | `8080` | `llama-server` (32B) |
| `agx-orin` | `8082` | Vision model (socket-activated) |
| `pihole` | `53` | Pi-hole FTL DNS |
| `pihole` | `80/443` | Caddy reverse proxy |

### Tailscale & Remote Access

`pihole` advertises the full `192.168.1.0/24` subnet route (`tailscale set --advertise-routes=192.168.1.0/24`). Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External access uses **Cloudflare Tunnel + Cloudflare Access** with Service Tokens; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.

### Systemd & Init Systems

Most nodes run **systemd** (Ubuntu/Debian). The `appliance-pi` worker runs **Alpine Linux with OpenRC** (no systemd, busybox userland)—use `community.general.apk` and `ansible.builtin.service` for package/service management. The `agx-orin` vision model uses a **systemd socket-activated** unit for on-demand loading.

### Sandbox & Staging Rules

Before running playbooks against `sandbox-pi` (`192.168.1.99`), always verify `ansible_connection` is set to `ssh` (never `local`). Container images must support `linux/arm64`. Use `--check --diff` mode for dry-run validation before applying to production nodes.

### PXE/TFTP Boot

Pi-hole's dnsmasq drop-in (`02-pxe.conf`) enables TFTP from `/opt/infra/pxe` and serves `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (UEFI x86_64) to non-Raspberry-Pi clients. Raspberry Pi MAC prefixes are matched separately for Pi-specific boot handling.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition

---
*Curated by Raphael from Git + RAG on 2026-12-23 02:05 AM EST.*
