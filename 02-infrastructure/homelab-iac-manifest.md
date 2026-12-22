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
| Sensory & RAG Hub | `orin-nano` | STT `:8001`, TTS `:8880`, RAG `:8002` |
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080` (32B) |
| Edge / DNS / Gateway | `pihole` (`192.168.1.2`) | Pi-hole, Caddy, Tailscale, PXE |
| CI / Staging Sandbox | `sandbox` | `--check --diff` dry-run target |
| Diskless PXE Workers | `appliance`, `worker-01` | Disposable Alpine Linux |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host entries to service playbooks like `pihole.yml`.

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so downstream playbooks (e.g., `deploy-ee-kanban.yml`) remain idempotent.

### Key dnsmasq Drop-ins

Deployed via `pihole.yml` to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — PXE/TFTP boot for x86 BIOS/EFI and Raspberry Pi detection via MAC prefix matching.
- **`05-raphael-dns.conf`** — Local split-DNS resolution for `raphael.home`.

### Remote Access

External clients connect via **Cloudflare Tunnel + Cloudflare Access** (HTTPS TCP 443 through `cloudflared`). Local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet. Tailscale advertises `192.168.1.0/24` for subnet routing.

---

## 3. Deployment & Wiring

### Playbook Execution Order

| Playbook | Target | Purpose |
|:--|:--|:--|
| `sync-network-truth.yml` | `pihole` | Sync DNS/DHCP/hosts from inventory |
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, PXE, autossh |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| Service playbooks (per node) | Various | Model servers, STT/TTS, RAG |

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

### Systemd & Services

- **`raphael-web`** — FastAPI/Uvicorn on `ai-master` (`:8090`).
- **`raphael-stt`**, **`raphael-tts`**, **`raphael-rag`** — Systemd units on `orin-nano`.
- **`llama-server`** — Systemd-managed on `z170n` and `agx-orin` with `q8_0` KV cache, 24,576 context.
- **`autossh`** — Tunnels Raphael traffic from `pihole` to `ai-master:8090`.
- **Caddy** — Runs in Docker with `network_mode: host` to avoid `userland-proxy` stalls for Tailscale clients.

### Guardrails

- [VLAN](/glossary#vlan) toggle on Goalake switch: **OFF** always.
- Caddy: `network_mode: host` mandatory.
- DNS changes: only via `sync-network-truth.yml`.
- Caddyfile changes: only via `deploy-cloudflare-https.yml`.
- After Caddyfile edits: `docker restart caddy`, verify `docker ps` shows `Up` and `HTTP/2 200`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring servers, networks, and services in version-controlled files rather than manual setup. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled by `faster-whisper`). |
| **TTS** | Text-to-S

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:21 AM EST.*
