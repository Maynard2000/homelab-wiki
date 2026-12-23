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
| CI / Staging Sandbox | `sandbox` (`192.168.1.22`) | Ansible `--check --diff` staging |
| Diskless Worker | `appliance` (`192.168.1.21`) | PXE-booted Alpine, `distcc` |
| Diskless Worker | `worker-01` (`192.168.1.70`) | PXE-booted Alpine worker |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) are managed through a **strict single-owner pipeline**:

- `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`.
- **Never** add DNS host tasks to `playbooks/pihole.yml` or any service playbook.
- To add a new subdomain or node, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run `sync-network-truth.yml`.

Caddy reverse-proxy configuration (`/opt/infra/caddy/Caddyfile`) is owned exclusively by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so downstream playbooks (e.g., `deploy-ee-kanban.yml`) remain idempotent.

### Tailscale & Remote Access

- `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy.

---

## 3. Deployment & Wiring

### Playbook Execution

All playbooks live under `~/homelab-iac/playbooks/`. Key playbooks:

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, DHCP, PXE, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render & push DNS/DHCP truth |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `z170n.yml` | `z170n` | Tier-1 GPU inference setup |

### Port Map

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `8090` | `ai-master` |
| STT (Whisper) | `8001` | `orin-nano` |
| RAG API | `8002` | `orin-nano` |
| Qdrant Vector DB | `6333` | `orin-nano` |
| TTS (Kokoro) | `8880` | `orin-nano` |
| LLM Inference | `8080` | `z170n`, `agx-orin` |
| Vision (VL) | `8082` | `agx-orin` |
| Pi-hole Web | `8080`/`8443` | `pihole` |
| Caddy HTTPS | `443` | `pihole` |

### Systemd & Services

- **`ai-master`:** `raphael-web` systemd unit runs `web.py` via Uvicorn on `:8090`.
- **`orin-nano`:** Separate units for `raphael-stt`, `raphael-tts`, `raphael-rag`, and `raphael-router`.
- **`z170n` / `agx-orin`:** `llama-server` with `24,576` context, `q8_0` KV cache. `agx-orin` adds Flash Attention and `--parallel 1`.
- **`pihole`:** `pihole-FTL` (DNS/DHCP/PXE), Caddy in Docker (`network_mode: host`), `autossh` tunnels to `ai-master:8090`.
- **`appliance`:** Alpine Linux with OpenRC (no `systemd`); uses `community.general.apk` and `ansible.builtin.service`.

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks across all nodes (8-thread pool). It

---
*Curated by Raphael from Git + RAG on 2026-12-23 04:59 PM EST.*
