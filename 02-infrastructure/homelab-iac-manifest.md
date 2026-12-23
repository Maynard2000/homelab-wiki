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
| Sensory & RAG Hub | `orin-nano` (`192.168.1.41`) | STT `:8001`, TTS `:8880`, RAG `:8002`, Qdrant `:6333` |
| Tier-1 Fast Tactician | `z170n` (`192.168.1.40`) | `llama-server` `:8080` (Qwen2.5-Coder-14B) |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.42`) | `llama-server` `:8080` (Qwen2.5-32B), Vision `:8082` |
| Edge / DNS / PXE | `pihole` (`192.168.1.2`) | Pi-hole FTL, Caddy, Tailscale, PXE/TFTP |
| CI / Sandbox | `sandbox` (`192.168.1.22`) | Ansible `--check --diff` staging |
| Diskless PXE Workers | `appliance` (`192.168.1.21`) | Disposable Alpine Linux workers |
| Diskless PXE Workers | `worker-01` (`192.168.1.70`) | Disposable PXE-booted workers |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) are managed through a **strict single-owner pipeline**:

- `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`.
- **Never** add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.
- To add a new subdomain or node, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run `sync-network-truth.yml`.

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so `deploy-ee-kanban.yml` remains idempotent.

### Tailscale & Remote Access

- Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy.

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks across all nodes (8-thread pool). It reads `inventory.json` for node addresses and sends push notifications if `pihole` Tailscale subnet routes drop or `tailscaled` becomes unhealthy.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole FTL, DHCP reservations, PXE/TFTP, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render and push DNS/DHCP/hosts truth |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, Docker Compose, Cloudflare tunnel |
| `alpine-mba-desktop.yml` | `alpine-mba` | Alpine Linux MBA desktop provisioning |

### Pi-hole Service Configuration

The `pihole.yml` playbook configures:

- **Static DHCP reservations** for all cluster nodes via `pihole-FTL --config dhcp.hosts`.
- **Upstream DNS** set to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **PXE/TFTP** via `dnsmasq.d` drop-in configs (`02-pxe.conf`) supporting BIOS and EFI x86_64 netboot (excluding Raspberry Pi MAC ranges).
- **Autossh tunnels** forwarding `:8090` to `ai-master` for Raphael web runner access.
- **[Docker](/glossary#docker), Tailscale, and [autossh](/glossary#autossh)** installed as prerequisites.

### Init System Variance

Not all nodes run `systemd`. The `appliance-pi` (`192.168.1.167`) runs **Alpine Linux with OpenRC** (busybox userland, `apk` package manager). Playbooks targeting it must use `community.general.apk` and `ansible.builtin.service`—never `systemd` modules. Always verify `ansible_connection` is SSH (never `local`) before running against sandbox nodes.

### Port Reference

| Service | Port | Node |
|:--|:--|:--|
| Raphael FastAPI | `:8090` | `ai-master` |
| STT (faster-whisper) | `:8001` | `orin-nano` |
| TTS (Kokoro-82M) | `:8880` | `orin-nano` |
| RAG / FastEmbed | `:8002` | `orin-nano`

---
*Curated by Raphael from Git + RAG on 2026-12-23 03:56 PM EST.*
