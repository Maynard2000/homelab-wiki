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
| Edge / DNS / PXE | `pihole` | Pi-hole, Caddy, Tailscale, PXE |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole DNS hosts, DHCP hosts, and `/etc/hosts`. Service playbooks must **never** add `pihole-FTL --config dns.hosts` tasks directly.

Caddy configuration lives exclusively under `deploy-cloudflare-https.yml`, which owns `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent.

### Network Invariants

- Caddy runs `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- Upstream DNS: `1.1.1.1` and `1.0.0.1`.
- External access uses **Cloudflare Tunnel + Cloudflare Access**; LAN clients resolve via split-DNS on `pihole` directly to Caddy.

### Platform-Specific Gotchas

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh`, never `local`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, dnsmasq, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP/hosts |
| `deploy-cloudflare-https.yml` | `pihole` | Caddy + Docker Compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent) |

### Pi-hole Service Stack

`pihole.yml` installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It enables Pi-hole v6 loading of `/etc/dnsmasq.d`, configures upstream DNS, and deploys custom dnsmasq drop-ins:

- **`02-pxe.conf`:** DHCP matching for BIOS/EFI x86_64 and Raspberry Pi MAC prefixes; enables TFTP at `/opt/infra/pxe` with `netboot.xyz` boot images.
- **`05-raphael-dns.conf`:** Static address resolution for `raphael.home` → `pihole` IP.

An `autossh` tunnel (`raphael-tunnel`) forwards port `8090` to `ai-master` for web runner access.

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` reads `inventory.json`, fans out health checks across all nodes via `ThreadPoolExecutor(max_workers=8)`, and sends a push notification if `pihole`'s Tailscale subnet route (`192.168.1.0/24`) drops or `tailscaled` becomes unhealthy.

### Storage & State Rules

- **Decoupled stateful databases (`DIR-001`):** PostgreSQL and SQLite reside on dedicated persistent volumes—never inside disposable OS roots.
- **Disposable workers (`DIR-003`):** PXE-booted nodes rebuild from IaC on demand.
- **Bulk storage (`DIR-002` / `PRJ-002`):** Planned SeaweedFS S3-compatible object store for photos, videos, and cluster artifacts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring all server configs in version-controlled files instead of manual setup. |
| **DNS** | Domain Name System—translates human-readable names (e.g., `wiki.home`) to IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **PXE** | Preboot eXecution Environment—boots a machine over the network instead of from a local disk. |
| **TFTP** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:37 PM EST.*
