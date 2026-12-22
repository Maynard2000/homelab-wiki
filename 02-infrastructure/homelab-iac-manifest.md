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

DNS and DHCP truth is governed by strict guardrails (`ingress-guardrails.md`):

- **`inventory.ini`** + **`scripts/render_network_truth.py`** + **`playbooks/sync-network-truth.yml`** are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`.
- **Never** add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.
- To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run `sync-network-truth.yml`.

### Caddy & HTTPS Ownership

- **`deploy-cloudflare-https.yml`** is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`.
- Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` stays idempotent.
- Caddy runs with `network_mode: host` to avoid Docker `userland-proxy` stalls with Tailscale subnet routing.

### Tailscale Invariants

- `pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- Windows clients must have no stale persistent routes (`route print 192.168.1.*`).
- External access uses **Cloudflare Tunnel + Cloudflare Access**; local LAN resolves via split-DNS on `pihole` → `caddy` without internet traversal.

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks (8-thread pool) across all nodes listed in `inventory.json`. It specifically monitors `pihole` for Tailscale subnet-route drops and fires push notifications when `tailscaled` is unhealthy.

---

## 3. Deployment & Wiring

### Playbook Ownership Map

| Playbook | Target | Manages |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, PXE, autossh |
| `sync-network-truth.yml` | `pihole` | DNS/DHCP hosts, `/etc/hosts` |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, docker-compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route blocks only |

### Pi-hole Service Configuration

The `pihole.yml` playbook deploys:

- **dnsmasq drop-ins** (`/etc/dnsmasq.d/`): PXE boot configs (`02-pxe.conf`) and Raphael DNS (`05-raphael-dns.conf`).
- **Docker infrastructure** at `/opt/infra/` for Caddy and related services.
- **Autossh tunnels** (e.g., `raphael-tunnel` forwarding `:8090` to `ai-master`).
- **Upstream DNS** set to `1.1.1.1` and `1.0.0.1`.

### Sandbox & Appliance Pitfalls

From `LESSONS.md`:

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh`, never `local`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` and `ansible.builtin.service` modules.

### Post-Deploy Verification

After Caddyfile edits: run `docker restart caddy`, then verify `docker ps` shows `Up` (not `Restarting`) and confirm `HTTP/2 200` on the target domain.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring all server configs in version-controlled files instead of manual setup. |
| **DNS** | Domain Name System—translates human-readable names (e.g., `wiki.home`) to IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on the network. |
| **PXE** | Preboot Execution Environment—boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol—simple protocol used by PXE to download boot files. |
| **ST

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:15 PM EST.*
