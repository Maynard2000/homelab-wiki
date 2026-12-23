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
| Edge / DNS / Gateway | `pihole` (`192.168.1.2`) | Pi-hole, Caddy, Tailscale, PXE/TFTP |
| CI / Staging Sandbox | `sandbox` (`192.168.1.22`) | `--check --diff` staging target |
| Diskless PXE Workers | `appliance` (`192.168.1.21`) | Disposable Alpine Linux workers |
| Diskless PXE Workers | `worker-01` (`192.168.1.70`) | Disposable Alpine Linux workers |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **sole owners** of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to service playbooks like `pihole.yml` (`DIR-007`).

Caddy configuration lives at `pihole:/opt/infra` and is owned exclusively by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so downstream playbooks (e.g., `deploy-ee-kanban.yml`) remain idempotent.

### Tailscale & Remote Access

`pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. External clients connect through **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet. Caddy runs in `network_mode: host` to avoid Docker `userland-proxy` stalls.

### Platform-Specific Init Systems

| Node | OS / Init | Package Mgr |
|:--|:--|:--|
| `appliance` | Alpine Linux / OpenRC | `apk` (no `systemd`) |
| `sandbox-pi` | ARM64 Linux / systemd | `apt` |
| `pihole` | Debian / systemd | `apt` |

Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against remote nodes.

---

## 3. Deployment & Wiring

### Key Playbooks & Scripts

| Playbook / Script | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, DHCP, PXE, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `alpine-mba-desktop.yml` | `alpine-mba` | Desktop provisioning |
| `render_network_truth.py` | local | Generate DNS truth from inventory |

### Port Map

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (faster-whisper) | `:8001` | `orin-nano` |
| RAG API | `:8002` | `orin-nano` |
| Qdrant Vector DB | `:6333` | `orin-nano` |
| TTS (Kokoro-82M) | `:8880` | `orin-nano` |
| LLM Inference | `:8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `:8082` | `agx-orin` |
| Pi-hole Web UI | `:8080`/`:8443` | `pihole` |
| Caddy Reverse Proxy | `:80`/`:443` | `pihole` |

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` runs concurrent health checks (8-thread pool) across all nodes listed in `inventory.json`. If `pihole` Tailscale is unhealthy or the `192.168.1.0/24` subnet route is dropped, it fires a push notification alert.

### Storage & State Rules

- **Stateful databases** (PostgreSQL for Immich, SQLite metadata) reside on dedicated persistent volumes—never inside disposable OS roots (`DIR-001`).
- **Bulk media & objects** target the active bulk-storage/S3 role (SeaweedFS once active) (`DIR-002`).
- **Worker nodes** boot via PXE/IaC and are fully disposable (`DIR-003`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term

---
*Curated by Raphael from Git + RAG on 2026-12-23 03:41 PM EST.*
