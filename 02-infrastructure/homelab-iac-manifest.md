# Homelab Infrastructure-as-Code, Networking & Services

## 1. Purpose & Architecture

The `homelab-iac` repository is the **single source of truth** for every node, service, DNS record, and reverse-proxy route in the homelab. Rather than hand-editing configs on individual machines, all state is declared in Ansible inventories, playbooks, and helper scripts, then committed to Git before execution. This enforces reproducible, auditable infrastructure.

The architecture is an **asymmetric 3-tier AI pipeline** orchestrated from a dedicated control plane:

- **Control Plane (`ai-master`):** Runs only lightweight Python/FastAPI routing (`~/lab-runner/web.py` on `:8090`), tool registries, and state management. Never hosts heavy model weights or vector databases.
- **Tier-0 Sensory & Memory Hub (`orin-nano`):** Handles STT (`:8001`), TTS (`:8880`), and RAG vector search (`:8002` / Qdrant `:6333`).
- **Tier-1 Fast Tactician (`z170n`):** Executes rapid coding and tool-calling loops on discrete GPU VRAM (`Qwen2.5-Coder-14B` on `:8080`).
- **Tier-2 Deep Strategist (`agx-orin`):** Handles complex multi-file reasoning and architecture diagnostics (`Qwen2.5-32B` on `:8080`).
- **Edge & Gateway (`pihole`):** DNS, DHCP, PXE/TFTP, Caddy reverse proxy, and Tailscale HTTPS gateway.

All nodes sit on a **flat Layer 2 subnet** (`192.168.1.0/24`) with static DHCP reservations. The Goalake 9-port switch (8× 2.5GbE + 1× 10GbE SFP+) connects everything, and its VLAN toggle must remain **OFF** (`DIR-004`) so all cluster nodes communicate freely.

---

## 2. Configuration & Components

### Inventory & Node Registry

The inventory is organized into Ansible groups that map directly to node roles. Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` (`DIR-006`).

| Group / Role | Hostname (`IP`) | Primary Responsibilities |
|:--|:--|:--|
| `[control]` | `ai-master` (`192.168.1.20`) | FastAPI harness, Ansible controller |
| `[sensory]` | `orin-nano` | STT, TTS, Qdrant RAG, NFS |
| `[tier1]` | `z170n` | Bare-metal GPU inference (14B) |
| `[tier2]` | `agx-orin` | Deep reasoning (32B), vision |
| `[edge]` | `pihole` (`192.168.1.2`) | DNS/DHCP, Caddy, Tailscale |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| `[workers]` | `appliance-pi` (`192.168.1.167`) | PXE-booted Alpine workers |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to service playbooks like `pihole.yml`. To add a subdomain, update `VHOSTS` in `render_network_truth.py` and run the sync playbook.

Caddy configuration (`/opt/infra/caddy/Caddyfile`) is **solely owned** by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` remains idempotent.

### Tailscale & Ingress

- Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- External access uses **Cloudflare Tunnel + Cloudflare Access** (HTTPS TCP 443 via `cloudflared`).
- Local LAN clients resolve internal domains via split-DNS on `pihole` → `caddy` without traversing the internet.

### Health Monitoring

`cluster_health.py` runs concurrent health checks across all nodes (8-thread pool). It reads `inventory.json` and flags issues like Tailscale subnet route drops on `pihole`, triggering push notifications.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole v6, dnsmasq drop-ins, PXE TFTP, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + docker-compose ownership |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection (idempotent) |

### Ports & Services

| Service | Host | Port |
|:--|:--|:--|
| Raphael Web UI | `ai-master` | `:8090` |
| STT (faster-whisper) | `orin-nano` | `:8001` |
| TTS (Kokoro-82M) | `orin-nano` | `:8880` |
| RAG (FastEmbed) | `orin-nano` | `:8002` |
| Qdrant Vector DB | `orin-nano` | `:6333` |
| LLM Tier-1 (14B) | `z170n` | `:8080` |
| LLM Tier-2 (32B) | `agx-orin` | `:8080` |
| Vision (VL-7B) | `agx-orin` | `:8082` |
| Pi-hole Web | `pihole` | `:8080` / `:8443` |
| Caddy Reverse Proxy | `pihole` | `:80` / `:443` |

### Systemd & Init Systems

Most nodes use **systemd** (Ubuntu/Debian). The `appliance-pi` runs **Alpine Linux** with OpenRC—use `community.general.apk` and `ansible.builtin.service` modules, never systemd units. Always verify `ansible_connection` is SSH (never `local`) before running playbooks against sandbox nodes.

### PXE & Disposable Workers

`pihole` serves PXE boot via dnsmasq drop-in (`02-pxe.conf`), matching BIOS/EFI client architectures and Raspberry Pi MAC prefixes. TFTP root is `/opt/infra/pxe`. Workers boot statelessly (`DIR-003`) and receive configuration via IaC at runtime.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring all infrastructure state in version-controlled files rather than manual edits. |
| **STT** | Speech-to-Text — converting audio input into transcribed text (handled by `faster-whisper`). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text output (handled by `Kokoro-82M`). |
| **RAG

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:19 AM EST.*
