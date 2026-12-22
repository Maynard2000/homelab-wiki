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
| Edge / DNS / PXE | `pihole` | Pi-hole, Caddy, Tailscale, TFTP |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |

### DNS & Reverse-Proxy Ownership

DNS and DHCP records are owned by **one pipeline only**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. These push entries into Pi-hole's `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks like `pihole.yml`.

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Kanban route markers (`# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE`) are preserved so `deploy-ee-kanban.yml` stays idempotent.

### Pi-hole dnsmasq Drop-ins

`pihole.yml` deploys custom dnsmasq configs to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`:** DHCP architecture matching (BIOS, EFI x86-64), Raspberry Pi MAC detection, TFTP root at `/opt/infra/pxe`, and `netboot.xyz` boot for non-Pi clients.
- **`05-raphael-dns.conf`:** Local DNS resolution for `raphael.home`.

Upstream DNS is set to Cloudflare (`1.1.1.1`, `1.0.0.1`). Pi-hole v6 requires `misc.etc_dnsmasq_d true` to load the drop-in directory.

### Sandbox & Appliance Differences

| Target | OS / Init | Package Mgr |
|:--|:--|:--|
| `sandbox-pi` | ARM64 Linux, systemd | `apt` |
| `appliance-pi` | Alpine Linux, OpenRC | `apk` |

Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against `sandbox-pi`. Container images on ARM64 nodes must support `linux/arm64`.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, dnsmasq, TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Push DNS/DHCP from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent) |

### Port Map

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (Whisper) | `:8001` | `orin-nano` |
| RAG API | `:8002` | `orin-nano` |
| Qdrant Vector DB | `:6333` | `orin-nano` |
| TTS (Kokoro) | `:8880` | `orin-nano` |
| LLM Inference | `:8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `:8082` | `agx-orin` |
| Pi-hole Web UI | `:8080`/`:8443` | `pihole` |
| Caddy Reverse Proxy | `:80`/`:443` | `pihole` |

### Tailscale & Remote Access

Caddy runs in `network_mode: host` on `pihole` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Pi-hole must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. The `cluster_health.py` tool monitors Tailscale health and sends push alerts if the subnet route drops.

External access uses **Cloudflare Tunnel + Cloudflare Access** with Service Tokens over HTTPS (TCP 443). Local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` reads `inventory.json`, fans out health checks to all nodes via a thread pool (8 workers), and returns consolidated status. It specifically watches for `tailscale: unhealthy` on `pihole` and triggers a push notification if the `192.168.1.0/24` subnet route is dropped.

---

## Learning

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:43 PM EST.*
