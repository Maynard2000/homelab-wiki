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
| Sensory & RAG Hub | `orin-nano` (`192.168.1.41`) | STT `:8001`, TTS `:8880`, Qdrant `:6333` |
| Tier-1 Fast Tactician | `z170n` (`192.168.1.40`) | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.42`) | `llama-server` `:8080` (32B), Vision `:8082` |
| Edge / DNS / PXE | `pihole` (`192.168.1.2`) | Pi-hole FTL, Caddy, Tailscale, TFTP |
| CI / Staging Sandbox | `sandbox` (`192.168.1.22`) | Ansible `--check --diff` staging |
| Diskless PXE Worker | `appliance` (`192.168.1.21`) | Alpine Linux, `distcc` |
| Diskless PXE Worker | `worker-01` (`192.168.1.70`) | Disposable PXE-booted worker |

### DNS & Reverse-Proxy Ownership

DNS and DHCP are managed through a **single pipeline**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. This is the **only** sanctioned path for adding subdomains or nodes to Pi-hole's `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks like `pihole.yml`.

Caddy configuration lives exclusively under `deploy-cloudflare-https.yml`, which owns `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so downstream playbooks (e.g., `deploy-ee-kanban.yml`) remain idempotent.

### Tailscale & Remote Access

`pihole` advertises the `192.168.1.0/24` subnet route via Tailscale. External clients connect through **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet. Caddy runs in `network_mode: host` to avoid Docker `userland-proxy` stalls.

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks across all nodes (8-thread pool). It reads `inventory.json` for node addresses and sends push notifications if `pihole`'s Tailscale subnet route drops.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, DHCP, PXE/TFTP, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `z170n.yml` | `z170n` | Tier-1 GPU inference setup |

### Pi-hole Playbook Highlights

`pihole.yml` configures:

- **Static DHCP reservations** for all 10 nodes via `pihole-FTL --config dhcp.hosts`.
- **Upstream DNS** set to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **PXE/TFTP** via `dnsmasq.d/02-pxe.conf` with `netboot.xyz` boot images for BIOS and EFI x86_64 clients (Raspberry Pi MAC ranges excluded).
- **Autossh tunnels** forwarding `ai-master:8090` for Raphael web runner access.
- **[Docker](/glossary#docker) + Tailscale** installed as prerequisites.

### Network Guardrails

- **Never** add DNS host entries outside `sync-network-truth.yml`.
- **Never** add Caddyfile tasks outside `deploy-cloudflare-https.yml`.
- Always verify `docker ps` shows `Up` (not `Restarting`) after Caddy edits.
- Ensure Windows has no stale persistent routes (`route print 192.168.1.*`).
- `sandbox-pi` (`192.168.1.99`) requires `ansible_connection: ssh`—never `local`.
- `appliance-pi` (`192.168.1.167`) runs Alpine Linux with OpenRC (no `systemd`); use `community.general.apk` and `ansible.builtin.service`.

### Storage & State Rules

- **Decoupled stateful databases** (PostgreSQL, SQLite) live on dedicated persistent volumes—never inside disposable OS roots (`DIR-001`).
- **Bulk media & objects** target the active bulk-storage/S3 role (SeaweedFS planned, `PRJ-002`).
- **Disposable workers** boot via PXE/IaC and hold no persistent state (`DIR-003`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring servers, networks, and

---
*Curated by Raphael from Git + RAG on 2026-12-23 05:03 PM EST.*
