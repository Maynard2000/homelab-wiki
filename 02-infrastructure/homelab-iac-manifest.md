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
| `[control]` | `ai-master` (`192.168.1.20`) | FastAPI harness (`:8090`), Ansible controller |
| `[tier0]` | `orin-nano` | STT (`:8001`), TTS (`:8880`), RAG (`:8002`/`:6333`) |
| `[tier1]` | `z170n` | `llama-server` 14B Coder (`:8080`) |
| `[tier2]` | `agx-orin` | `llama-server` 32B (`:8080`), Vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS, Caddy proxy, Tailscale |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| `[workers]` | `appliance-pi` (`192.168.1.167`) | PXE-booted Alpine workers |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to service playbooks like `pihole.yml`. To add a subdomain, update `VHOSTS` in `render_network_truth.py` and run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Docker Compose Ownership

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent. Always `docker restart caddy` after edits and verify `docker ps` shows `Up` with `HTTP/2 200`.

### Tailscale Invariants

Caddy runs `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`, `dns.listeningMode = ALL`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Ensure `pihole` advertises `192.168.1.0/24` and Windows has no stale persistent routes.

### Sandbox & Appliance Pitfalls

- **`sandbox-pi` (`192.168.1.99`):** ARM64 — always verify container images support `linux/arm64`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`). Use `community.general.apk` and `ansible.builtin.service`.
- Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against `sandbox-pi`.

---

## 3. Deployment & Wiring

### Key Ports

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `8090` | `ai-master` |
| STT (Whisper) | `8001` | `orin-nano` |
| RAG / Qdrant | `8002` / `6333` | `orin-nano` |
| TTS (Kokoro) | `8880` | `orin-nano` |
| LLM Inference | `8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `8082` | `agx-orin` |
| Pi-hole Web UI | `8080`/`8443` | `pihole` |
| Caddy Reverse Proxy | `80`/`443` | `pihole` |

### Systemd & Services

- **`ai-master`:** `raphael-web` (FastAPI/Uvicorn on `:8090`).
- **`orin-nano`:** `raphael-stt`, `raphael-tts`, `raphael-rag`, `raphael-router` — all systemd units.
- **`z170n` / `agx-orin`:** `llama-server` with `24,576` context, `q8_0` KV cache. `agx-orin` adds Flash Attention and `--parallel 1`. Vision model (`:8082`) uses a systemd socket for on-demand activation.
- **`pihole`:** `pihole-FTL` (DNS/DHCP/PXE), `caddy` (Docker, host networking), `cloudflared` tunnel, `autossh` tunnels (e.g., `raphael-tunnel` → `ai-master:8090`).

### Playbooks & Execution Order

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, Docker, autossh |
| `sync-network-truth.yml` | `pihole` | DNS/DHCP/hosts sync |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent) |

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` reads `inventory.json`, fans out health checks across all nodes via a thread pool (8 workers), and returns a consolidated status report. It includes a **Tailscale alert**: if `pihole` reports `tailscale: unhealthy`, a push notification fires warning that the `192.168.1.

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:16 AM EST.*
