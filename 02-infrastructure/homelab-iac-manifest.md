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
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (Qwen2.5-Coder-14B) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080`, Vision `:8082` |
| Edge / DNS / Gateway | `pihole` | Pi-hole FTL, Caddy, Tailscale, PXE/TFTP |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | Ansible `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, `cloudflared` |
| Diskless Workers | `worker-01` | PXE-booted Alpine, `distcc` |

### DNS & Ingress Ownership

DNS and DHCP records are owned by **one pipeline only**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. This pipeline writes Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` on `pihole`. **Never** add `pihole-FTL --config dns.hosts` tasks to service playbooks like `pihole.yml`.

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so downstream playbooks (e.g., `deploy-ee-kanban.yml`) remain idempotent.

### Pi-hole Service Configuration

The `pihole.yml` playbook configures:

- **Upstream DNS:** `1.1.1.1` and `1.0.0.1` via `pihole-FTL --config dns.upstreams`.
- **dnsmasq drop-ins:** `02-pxe.conf` (PXE/TFTP boot for BIOS, EFI, and Raspberry Pi MAC ranges) and `05-raphael-dns.conf` (local resolution for `raphael.home`).
- **Autossh tunnels:** `raphael-tunnel` forwarding port `8090` to `ai-master`.
- **Packages:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### Tailscale & Remote Access

`pihole` advertises the `192.168.1.0/24` subnet route (`tailscale set --advertise-routes=192.168.1.0/24`). Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` reads `inventory.json`, fans out health checks across all nodes using a thread pool (8 workers), and returns consolidated status. It includes a specific alert: if `pihole` reports `tailscale: unhealthy`, it sends a push notification warning that the `192.168.1.0/24` subnet route has dropped.

---

## 3. Deployment & Wiring

### Playbook Execution Order

| Step | Playbook / Script | Target | Purpose |
|:--|:--|:--|:--|
| 1 | `sync-network-truth.yml` | `pihole` | Sync DNS/DHCP from inventory |
| 2 | `pihole.yml` | `pihole` | Pi-hole, dnsmasq, autossh, Docker |
| 3 | `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + docker-compose |
| 4 | Service playbooks | Per-node | Role-specific services |

### Key Ports & Services

| Host | Port | Service |
|:--|:--|:--|
| `ai-master` | `8090` | Raphael FastAPI web runner |
| `orin-nano` | `8001` | STT (`faster-whisper`) |
| `orin-nano` | `8880` | TTS (`Kokoro-82M`) |
| `orin-nano` | `8002` / `6333` | RAG API / Qdrant |
| `z170n` | `8080` | `llama-server` (14B) |
| `agx-orin` | `8080` | `llama-server` (32B) |
| `agx-orin` | `8082` | Vision (on-demand socket) |
| `pihole` | `80` / `443` | Caddy reverse proxy |
| `pihole` | `8080` / `8443` | Pi-hole web UI |

### Sandbox & Appliance Pitfalls

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH (never `local`) before running playbooks

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:34 PM EST.*
