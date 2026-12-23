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
| Diskless PXE Workers | `appliance-pi` | Alpine Linux, `distcc`, disposable |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to `playbooks/pihole.yml` directly.

Caddy configuration lives at `pihole:/opt/infra/caddy/Caddyfile`, managed exclusively by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers for idempotent route injection.

### Tailscale & Remote Access

`pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker userland-proxy stalls. External clients connect via Cloudflare Tunnel + Cloudflare Access with Service Tokens.

---

## 3. Deployment, Wiring & Playbooks

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole FTL, dnsmasq drop-ins, autossh tunnels, Docker |
| `sync-network-truth.yml` | `pihole` | Render & push DNS/DHCP/hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + docker-compose for HTTPS |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection (idempotent) |

### Port Map

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (faster-whisper) | `:8001` | `orin-nano` |
| RAG API | `:8002` | `orin-nano` |
| TTS (Kokoro-82M) | `:8880` | `orin-nano` |
| Qdrant Vector DB | `:6333` | `orin-nano` |
| LLM Inference | `:8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `:8082` | `agx-orin` |
| Pi-hole Web UI | `:8080`/`:8443` | `pihole` |
| Caddy Reverse Proxy | `:80`/`:443` | `pihole` |

### Systemd & Service Management

Most inference nodes run `llama-server` as a systemd service. `agx-orin` uses a **systemd socket-activated** unit for the vision model (`:8082`), spinning it up on-demand. `pihole` runs Caddy and Pi-hole FTL as native services; Docker containers (Caddy, kanban) use `docker-compose` at `/opt/infra`.

**Sandbox caveat:** `appliance-pi` runs Alpine Linux with OpenRC (no systemd). Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `sandbox-pi`.

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` reads `inventory.json`, fans out health checks across all nodes via `ThreadPoolExecutor(max_workers=8)`, and triggers a Pushover alert if `pihole`'s Tailscale subnet route (`192.168.1.0/24`) drops or `tailscaled` becomes unhealthy.

### Guardrails Summary

1. **DNS/DHCP:** Only `sync-network-truth.yml` writes Pi-hole host records.
2. **Caddy:** Only `deploy-cloudflare-https.yml` owns `Caddyfile` and `docker-compose.yml`.
3. **Network:** VLAN toggle OFF; [Caddy](/glossary#caddy) in host mode; no stale Windows persistent routes.
4. **ARM64:** Always verify container images support `linux/arm64` for Pi targets.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring servers, networks, and services in version-controlled files rather than manual setup. |
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol —

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:17 PM EST.*
