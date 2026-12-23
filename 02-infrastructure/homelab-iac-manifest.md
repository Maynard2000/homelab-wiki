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

DNS and DHCP truth is owned by **exactly one pipeline**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. This pipeline is the sole writer of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` on `pihole`. **Never** add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.

Caddy configuration is owned by `deploy-cloudflare-https.yml`, the sole writer of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so `deploy-ee-kanban.yml` remains idempotent.

### Key Playbooks & Scripts

| File | Purpose |
|:--|:--|
| `playbooks/pihole.yml` | Pi-hole FTL, dnsmasq drop-ins, autossh tunnels, Docker |
| `playbooks/sync-network-truth.yml` | Render & push DNS/DHCP truth to Pi-hole |
| `deploy-cloudflare-https.yml` | Caddyfile + Docker Compose for reverse proxy |
| `deploy-telemetry.yml` | Telemetry stack deployment |
| `scripts/render_network_truth.py` | Generate Pi-hole hosts from inventory |
| `lab-runner/tools/cluster_health.py` | Parallel health checks across all nodes |

### Tailscale & Network Invariants

Caddy runs with `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. The `pihole` node must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Windows clients must have no stale persistent routes (`route print 192.168.1.*`).

---

## 3. Deployment & Wiring

### Ports & Service Map

| Hostname (`IP`) | Port | Service / Protocol |
|:--|:--|:--|
| `ai-master` | `:8090` | FastAPI/Uvicorn web runner |
| `orin-nano` | `:8001` | `faster-whisper` STT |
| `orin-nano` | `:8880` | `Kokoro-82M` TTS |
| `orin-nano` | `:6333` | Qdrant vector DB |
| `z170n` | `:8080` | `llama-server` (14B Coder) |
| `agx-orin` | `:8080` | `llama-server` (32B) |
| `agx-orin` | `:8082` | `Qwen2.5-VL-7B` vision (socket) |
| `pihole` | `:80/:443` | Caddy reverse proxy (host mode) |
| `pihole` | `:53` | Pi-hole FTL DNS |
| `pihole` | `:67/69` | DHCP + TFTP (PXE boot) |

### Systemd & Service Management

Most nodes run standard `systemd` units. The `appliance-pi` is an exception: it runs **Alpine Linux with OpenRC** (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management on that node. Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `sandbox-pi` (`192.168.1.99`).

### PXE Boot & Disposable Workers

Pi-hole's dnsmasq drop-in `02-pxe.conf` handles PXE/TFTP netboot. It matches BIOS and EFI x86_64 client architectures, serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from `/opt/infra/pxe`, and excludes Raspberry Pi MAC prefixes (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) from x86 netboot.

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` reads `inventory.json`, then fans out parallel health checks (8 threads) across all nodes. It specifically monitors `pihole` for Tailscale subnet route health—if `tailscale: unhealthy` is detected or the `192.168.1.0/24` route drops, it fires a push notification alert.

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:56 PM EST.*
