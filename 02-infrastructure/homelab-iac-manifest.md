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
| `[sensory]` | `orin-nano` | STT (`:8001`), TTS (`:8880`), RAG/Qdrant (`:8002`/`:6333`) |
| `[tier1]` | `z170n` | `llama-server` 14B Coder (`:8080`), fast tool loops |
| `[tier2]` | `agx-orin` | `llama-server` 32B (`:8080`), vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS, Caddy proxy, Tailscale, PXE/TFTP |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | ARM64 staging, `--check --diff` dry runs |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, `cloudflared` tunnel |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) records are **not** managed by service playbooks. The sole owners are:

1. `inventory.ini` — canonical host-to-IP mapping.
2. `scripts/render_network_truth.py` — generates Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` entries from the `VHOSTS` dictionary.
3. `playbooks/sync-network-truth.yml` — pushes rendered truth to `pihole`.

To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

Caddy configuration lives at `/opt/infra/caddy/Caddyfile` on `pihole` and is owned exclusively by `deploy-cloudflare-https.yml`. Service playbooks must never re-add Caddyfile or `docker-compose.yml` tasks.

### Key Service Ports

| Service | Host | Port | Protocol |
|:--|:--|:--|:--|
| Raphael Web UI | `ai-master` | `8090` | HTTP/FastAPI |
| STT (Whisper) | `orin-nano` | `8001` | HTTP |
| TTS (Kokoro) | `orin-nano` | `8880` | HTTP |
| Qdrant Vector DB | `orin-nano` | `6333` | HTTP/gRPC |
| LLM Inference | `z170n` / `agx-orin` | `8080` | HTTP |
| Caddy Reverse Proxy | `pihole` | `80`/`443` | HTTP/HTTPS |
| Pi-hole Admin | `pihole` | `80`/`8443` | HTTP/HTTPS |

---

## 3. Deployment & Wiring

### Playbook Execution Order

1. **`sync-network-truth.yml`** — Push DNS/DHCP records to Pi-hole.
2. **`pihole.yml`** — Install packages (`autossh`, `docker.io`, `tailscale`), deploy dnsmasq drop-ins (PXE, Raphael DNS), configure upstreams (`1.1.1.1`, `1.0.0.1`), enable `/etc/dnsmasq.d` loading.
3. **`deploy-cloudflare-https.yml`** — Render Caddyfile, deploy Docker Compose stack, restart Caddy container.

### Systemd & Container Services

- **`ai-master`:** `raphael-web` runs as a systemd service executing `~/lab-runner/web.py` via Uvicorn on `:8090`.
- **`orin-nano`:** `raphael-stt`, `raphael-tts`, and `raphael-rag` run as independent systemd units.
- **`z170n` / `agx-orin`:** `llama-server` runs as a systemd service with `--ctx-size 24576`, `q8_0` KV cache.
- **`pihole`:** Caddy runs in Docker with `network_mode: host` to avoid `userland-proxy` stalls. Pi-hole-FTL runs natively.
- **`appliance-pi`:** Alpine Linux with OpenRC (no systemd). Use `community.general.apk` and `ansible.builtin.service` modules.

### Tailscale & Remote Access

`pihole` advertises the `192.168.1.0/24` subnet route via `tailscale set --advertise-routes=192.168.1.0/24`. External clients connect through Cloudflare Tunnel + Cloudflare Access. Local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet. The `cluster_health.py` tool monitors Tailscale health and sends push alerts if the subnet route drops.

### Sandbox & Staging Rules

- `sandbox-pi` (`192.168.1.99`): ARM64 — always verify container images support `linux/arm64`.
- `appliance-pi` (`192.168.1.167`): Alpine/OpenRC — no `systemd`, busybox userland.
- Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against sandbox nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring server configs in version-controlled files instead of manual edits |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:36 PM EST.*
