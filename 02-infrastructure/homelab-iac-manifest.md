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
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (14B) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080` (32B) |
| Edge / DNS / Gateway | `pihole` | Pi-hole, Caddy, Tailscale, PXE |
| CI / Staging Sandbox | `sandbox-pi` | `--check --diff` staging |
| Diskless PXE Workers | `appliance-pi` | Alpine Linux, `distcc` |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **sole owners** of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks. To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Tailscale Invariants

- `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`.
- Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- `pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- After any `Caddyfile` edit, run `docker restart caddy` and verify `docker ps` shows `Up` with `HTTP/2 200`.

### Sandbox & Appliance Pitfalls

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh` (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, dnsmasq, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP/hosts truth |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent) |

### Port Map

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (Whisper) | `:8001` | `orin-nano` |
| RAG / FastEmbed | `:8002` | `orin-nano` |
| TTS (Kokoro) | `:8880` | `orin-nano` |
| Qdrant Vector DB | `:6333` | `orin-nano` |
| LLM Inference | `:8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `:8082` | `agx-orin` |
| Pi-hole Web UI | `:8080`/`:8443` | `pihole` |
| Caddy Reverse Proxy | `:80`/`:443` | `pihole` |

### Systemd & Service Management

Most inference nodes run `llama-server` as a systemd unit. On `appliance-pi` (Alpine/OpenRC), use `ansible.builtin.service` with OpenRC init scripts instead. The `pihole` node manages Caddy via Docker Compose (`/opt/infra/docker-compose.yml`) and autossh tunnels for remote access to `ai-master:8090`.

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks across all nodes (8-thread pool). It reads `inventory.json` for node addresses and sends push notifications if `pihole` Tailscale subnet routes drop.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring all infrastructure in version-controlled files rather than manual setup |
| **STT** | Speech-to-Text—transcribing voice audio into text (Whisper on `orin-nano`) |
| **TTS** | Text-to-Speech—synthesizing spoken audio from text (Kokoro on `orin-nano`) |
| **RAG** | Retrieval-Augmented Generation—fetching relevant documents from a vector DB to ground LLM answers |
| **DNS** | Domain Name System—resolving hostnames to IP addresses |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:52 PM EST.*
