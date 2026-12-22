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
| Edge / DNS / Gateway | `pihole` | Pi-hole, Caddy, Tailscale, PXE |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |

### DNS & Ingress Ownership

DNS and DHCP records are owned by **one pipeline only**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks. To add a subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run the sync playbook.

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so downstream playbooks (e.g., `deploy-ee-kanban.yml`) remain idempotent.

### Tailscale & Remote Access

`pihole` advertises the `192.168.1.0/24` subnet route via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains through split-DNS on `pihole` directly to Caddy without traversing the internet.

### Platform-Specific Notes

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH (never `local`) before running playbooks.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service` modules.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, dnsmasq, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |

### Pi-hole Service Configuration

`pihole.yml` installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It enables Pi-hole v6 loading of `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`, sets upstream DNS to `1.1.1.1` and `1.0.0.1`, and deploys custom dnsmasq drop-ins:

- **`02-pxe.conf`:** DHCP matching for BIOS/EFI clients, Raspberry Pi MAC detection, TFTP root at `/opt/infra/pxe`, and `netboot.xyz` boot for x86 clients.
- **`05-raphael-dns.conf`:** Local DNS resolution for `raphael.home`.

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

### Health Monitoring

The `cluster_health.py` tool runs concurrent health checks across all nodes (8-thread pool), reading from `inventory.json`. It monitors Tailscale status on `pihole` and sends push notifications if the subnet route `192.168.1.0/24` drops or `tailscaled` becomes unhealthy.

### Storage & State Rules

Stateful databases (PostgreSQL for Immich, SQLite metadata) reside on dedicated persistent storage volumes—never inside disposable OS roots (`DIR-001`). Worker nodes boot via PXE/I

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:43 AM EST.*
