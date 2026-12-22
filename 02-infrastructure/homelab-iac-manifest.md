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
| Edge / DNS / Gateway | `pihole` | Pi-hole DNS, Caddy, Tailscale, PXE/TFTP |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) records are managed through a **strict single-source-of-truth pipeline**:

1. Update `inventory.ini` or `VHOSTS` in `scripts/render_network_truth.py`.
2. Run `ansible-playbook playbooks/sync-network-truth.yml` to push `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` to `pihole`.

**Never** add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook—this would create drift.

Caddy configuration (`/opt/infra/caddy/Caddyfile` and `docker-compose.yml`) is owned **exclusively** by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` remains idempotent.

### Pi-hole dnsmasq Drop-ins

The `pihole.yml` playbook deploys custom dnsmasq configs to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`:** PXE boot matching for BIOS (`option:client-arch,0`), UEFI x86 (`7`/`9`), and Raspberry Pi MAC ranges. Serves `netboot.xyz.kpxe` / `.efi` via TFTP at `/opt/infra/pxe`.
- **`05-raphael-dns.conf`:** Local DNS override for `raphael.home` → `pihole` IP.

Upstream DNS is set to Cloudflare (`1.1.1.1`, `1.0.0.1`). Pi-hole v6 requires `misc.etc_dnsmasq_d true` to load drop-in files.

### Caddy & Tailscale Invariants

Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. The `pihole` node must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Windows clients must have no stale persistent routes (`route print 192.168.1.*`).

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` performs concurrent health checks across all inventory nodes using a thread pool (`max_workers=8`). It reads `inventory.json` and flags Tailscale route drops on `pihole` with a push notification alert.

---

## 3. Deployment & Wiring

### Playbook Ownership Map

| Playbook | Target | Manages |
|:--|:--|:--|
| `pihole.yml` | `pihole` | dnsmasq, autossh tunnels, Docker |
| `sync-network-truth.yml` | `pihole` | DNS/DHCP hosts, `/etc/hosts` |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, docker-compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route blocks |

### Key Ports & Services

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

### Sandbox & Appliance Rules

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH (never `local`) before running playbooks.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:48 PM EST.*
