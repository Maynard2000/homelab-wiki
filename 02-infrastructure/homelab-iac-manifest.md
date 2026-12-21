# Homelab Infrastructure-as-Code, Networking & Services

## 1. Purpose & Architecture

The `homelab-iac` repository is the **single source of truth** for every node, service, DNS record, and reverse-proxy route in the homelab. Rather than hand-editing configs on individual machines, all state is declared in Ansible inventories, playbooks, and helper scripts, then committed to Git before execution. This enforces reproducible, auditable infrastructure.

The architecture is an **asymmetric 3-tier AI pipeline** orchestrated from a dedicated control plane:

- **Control Plane (`ai-master`):** Runs only lightweight Python/FastAPI routing, tool registries, and state management. Never hosts heavy model weights or vector databases.
- **Tier-0 Sensory & Memory Hub (`orin-nano`):** Handles speech-to-text, text-to-speech, and RAG vector search.
- **Tier-1 Fast Tactician (`z170n`):** Executes rapid coding and tool-calling loops on discrete GPU VRAM.
- **Tier-2 Deep Strategist (`agx-orin`):** Handles complex multi-file reasoning and architecture diagnostics.
- **Edge & Gateway (`pihole`):** DNS, DHCP, reverse proxy, and Tailscale HTTPS gateway.

All nodes sit on a **flat Layer 2 subnet** (`192.168.1.0/24`) with static DHCP reservations. The Goalake 9-port switch (8× 2.5GbE + 1× 10GbE SFP+) connects everything, and its VLAN toggle must remain **OFF** (`DIR-004`) so all cluster nodes communicate freely.

---

## 2. Configuration & Components

### Inventory & Node Registry

The inventory is organized into Ansible groups that map directly to node roles. Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` (`DIR-006`).

| Group / Role | Hostname (`IP`) | Primary Responsibilities |
|:--|:--|:--|
| `[control]` | `ai-master` (`192.168.1.20`) | FastAPI harness (`:8090`), tool registry, Ansible controller |
| `[tier0]` | `orin-nano` | STT (`:8001`), TTS (`:8880`), RAG/Qdrant (`:8002`/`:6333`) |
| `[tier1]` | `z170n` | `llama-server` 14B coder (`:8080`), fast tool loops |
| `[tier2]` | `agx-orin` | `llama-server` 32B strategist (`:8080`), vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS, Caddy proxy, Tailscale gateway, PXE/TFTP |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | Ansible `--check --diff` staging, ARM64 prototyping |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux edge worker (OpenRC, no systemd) |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) records are **not** managed by service playbooks. The sole owners are:

1. `inventory.ini` + `scripts/render_network_truth.py`
2. `playbooks/sync-network-truth.yml`

These push Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` entries. To add a subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run the sync playbook.

Caddy configuration lives at `/opt/infra/caddy/Caddyfile` on `pihole` and is **exclusively** owned by `deploy-cloudflare-https.yml`. Service playbooks must never re-add Caddyfile tasks.

### Key Playbook Responsibilities

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Packages, dnsmasq drop-ins, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | DNS/DHCP hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + docker-compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent markers) |

### Sandbox & Appliance Caveats

- **`sandbox-pi` (`192.168.1.99`):** ARM64 — always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh` (never `local`) before running playbooks.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service` modules.

---

## 3. Deployment & Wiring

### Ports & Services

| Hostname (`IP`) | Port | Service |
|:--|:--|:--|
| `ai-master` (`192.168.1.20`) | `8090` | Raphael FastAPI/Uvicorn web runner |
| `orin-nano` | `8001` | `faster-whisper` STT |
| `orin-nano` | `8880` | `Kokoro-82M` TTS |
| `orin-nano` | `8002` / `6333` | RAG / Qdrant vector DB |
| `z170n` | `8080` | `llama-server` 14B (q8_0, 24K ctx) |
| `agx-orin` | `8080` | `llama-server` 32B (Flash Attn) |
| `agx-orin` | `8082` | `Qwen2.5-VL-7B` vision (socket) |
| `pihole` (`192.168.1.2`) | `53` | Pi-hole FTL DNS |
| `pihole` | `80`/`443` | Caddy reverse proxy (host mode) |
| `pihole` | `8080`/`8443` | Pi-hole web UI |

### Tailscale & Remote Access

- `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- External clients connect through **Cloudflare Tunnel + Cloudflare Access** (HTTPS TCP 443 via `cloudflared`).
- Local LAN clients resolve internal domains via split-DNS on `pihole` → `caddy` directly, without traversing the internet.
- Caddy runs in `network_mode: host` to avoid Docker `userland-proxy` stalls with Tailscale subnet routing.

### Systemd & Service Management

On `ai-master`, the Raphael web runner is managed as `raphael-web` (systemd unit running `~/lab-runner/web.py`). On `orin-nano`, services include `raphael-router`, `raphael-stt`, `raphael-tts`, and `raphael-rag`. On `agx-orin` and `z170n`, `llama-server` instances run as systemd services. The `appliance-pi` uses OpenRC init scripts exclusively.

### Health Monitoring

The `cluster_health.py` tool (`lab-runner/tools/`) reads `inventory.json`, fans out parallel health checks (8 threads), and returns per-node status

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:58 PM EST.*
