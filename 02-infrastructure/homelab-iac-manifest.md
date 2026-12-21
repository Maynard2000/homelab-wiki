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
| `[tier1]` | `z170n` | `llama-server` 14B coder (`:8080`) |
| `[tier2]` | `agx-orin` | `llama-server` 32B (`:8080`), vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | DNS/DHCP, Caddy proxy, Tailscale gateway |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging, ARM64 prototyping |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC disposable worker |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) records are **not** managed by service playbooks. The sole owners are:

1. `inventory.ini` + `scripts/render_network_truth.py`
2. `playbooks/sync-network-truth.yml`

These push `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` entries to `pihole`. Adding a subdomain means updating `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then running the sync playbook.

Caddy configuration (`/opt/infra/caddy/Caddyfile`) is owned exclusively by `deploy-cloudflare-https.yml`. Service playbooks must never re-add Caddyfile tasks. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent.

### Key dnsmasq Drop-ins

`pihole.yml` deploys custom files into `/etc/dnsmasq.d/`:

- **`02-pxe.conf`** — PXE/TFTP boot for BIOS and UEFI x86 clients via `netboot.xyz`, with Raspberry Pi MAC exclusion.
- **`05-raphael-dns.conf`** — Local DNS resolution for `raphael.home`.

### Platform-Specific Notes

- **`sandbox-pi` (`192.168.1.99`):** ARM64 — always verify container images support `linux/arm64`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` and `ansible.builtin.service`.
- **Inventory connections:** Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against sandbox nodes.

---

## 3. Deployment & Wiring

### Ports & Services

| Hostname (`IP`) | Port(s) | Service |
|:--|:--|:--|
| `ai-master` (`192.168.1.20`) | `:8090` | Raphael FastAPI/Uvicorn web runner |
| `orin-nano` | `:8001`, `:8880` | STT (faster-whisper), TTS (Kokoro) |
| `orin-nano` | `:8002`, `:6333` | RAG (FastEmbed), Qdrant vector DB |
| `z170n` | `:8080` | `llama-server` Qwen2.5-Coder-14B |
| `agx-orin` | `:8080`, `:8082` | `llama-server` 32B, vision socket |
| `pihole` (`192.168.1.2`) | `:80`, `:443` | Caddy reverse proxy (host mode) |
| `pihole` | `:8080`, `:8443` | Pi-hole web UI |

### Tailscale & Remote Access

`pihole` advertises the `192.168.1.0/24` subnet route (`tailscale set --advertise-routes=192.168.1.0/24`). Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains through split-DNS on `pihole` directly to Caddy.

### Systemd & Service Management

On `ai-master`, the Raphael web runner is managed as a systemd service (`raphael-web`). On `orin-nano`, STT/TTS/RAG run as individual systemd units (`raphael-stt`, `raphael-tts`, `raphael-rag`). On `appliance-pi`, services use OpenRC init scripts instead.

### Playbook Execution Order

1. **`sync-network-truth.yml`** — Push DNS/DHCP/hosts to `pihole`.
2. **`pihole.yml`** — Install packages, configure dnsmasq drop-ins, deploy autossh tunnels, set up `/opt/infra` directory structure.
3. **`deploy-cloudflare-https.yml`** — Deploy Caddyfile and Docker Compose stack.
4. **Service playbooks** — Deploy individual node services ([STT](/glossary#stt), [TTS](/glossary#tts), inference, etc.).

### Health Monitoring

The `cluster_health.py` tool (`lab-runner/tools/`) reads `inventory.json`, fans out health checks across all nodes using a thread pool (max 8 workers), and returns consolidated status. It includes a specific alert: if `pihole` reports `tailscale: unhealthy`, a push notification fires warning that the

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:41 PM EST.*
