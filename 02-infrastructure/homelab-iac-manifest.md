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
| `[tier1]` | `z170n` | `llama-server` 14B Coder (`:8080`) |
| `[tier2]` | `agx-orin` | `llama-server` 32B (`:8080`), Vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS, Caddy proxy, Tailscale |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | Ansible `--check --diff` staging |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, edge worker |

### DNS & Reverse-Proxy Ownership

DNS and DHCP records are owned by **one pipeline only**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks like `pihole.yml`.

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent.

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |

### Platform-Specific Notes

- **`sandbox-pi` (`192.168.1.99`):** ARM64 — always verify container images support `linux/arm64`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **Inventory connections:** Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against `sandbox-pi`.

---

## 3. Deployment & Wiring

### Ports & Services

| Hostname (`IP`) | Port | Service |
|:--|:--|:--|
| `ai-master` (`192.168.1.20`) | `:8090` | Raphael FastAPI/Uvicorn |
| `orin-nano` | `:8001` | `faster-whisper` STT |
| `orin-nano` | `:8880` | `Kokoro-82M` TTS |
| `orin-nano` | `:6333` | Qdrant vector DB |
| `z170n` | `:8080` | `llama-server` 14B |
| `agx-orin` | `:8080` | `llama-server` 32B |
| `pihole` (`192.168.1.2`) | `:8080`/`:8443` | Pi-hole web UI |

### Tailscale & Remote Access

`pihole` must advertise the full subnet route:

```bash
tailscale set --advertise-routes=192.168.1.0/24
```

Caddy runs with `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` performs concurrent health checks across all nodes (8-thread pool). It reads `inventory.json` and flags issues such as Tailscale subnet route drops on `pihole`, triggering push notifications.

### DNS & dnsmasq Configuration

`pihole.yml` deploys custom dnsmasq drop-ins to `/etc/dnsmasq.d/`, including PXE boot support (`02-pxe.conf`) with `netboot.xyz` for BIOS/EFI clients, and Raphael DNS routing (`05-raphael-dns.conf`). Pi-hole v6 requires `misc.etc_dnsmasq_d true` to load these files. Upstream DNS is set to Cloudflare (`1.1.1.1`, `1.0.0.1`).

### Storage & State Rules

- **Stateful databases** (PostgreSQL for Immich, SQLite metadata) reside on dedicated persistent storage volumes — never inside disposable OS roots (`DIR-001`).
- **Bulk media & objects** target the active bulk-storage/S3 role (SeaweedFS once active, `PRJ-002`).
- **Worker nodes** boot via PXE/IaC and are disposable (`DIR-003`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring all server configs in version-controlled files instead of manual edits |
| **DNS** | Domain

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:03 PM EST.*
