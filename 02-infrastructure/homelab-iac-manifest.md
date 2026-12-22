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
| Sensory & RAG Hub | `orin-nano` | STT `:8001`, TTS `:8880`, Qdrant `:6333` |
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080` (32B), Vision `:8082` |
| Edge / DNS / Gateway | `pihole` | Pi-hole FTL, Caddy, Tailscale, PXE/TFTP |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, `cloudflared` |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to service playbooks like `pihole.yml`. To add a subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Cloudflare HTTPS

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside the playbook so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale Invariants

`pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Windows clients must have no stale persistent routes (`route print 192.168.1.*`). External access flows through **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks (8-thread pool) across all nodes listed in `inventory.json`. It specifically monitors `pihole` for Tailscale subnet-route drops and fires push notifications when `tailscaled` is unhealthy.

---

## 3. Deployment & Wiring

### Playbook Execution Flow

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, PXE, autossh, Docker |
| `sync-network-truth.yml` | `pihole` | DNS/DHCP/hosts sync from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, compose, HTTPS routes |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection (idempotent) |

### Pi-hole Service Configuration

`pihole.yml` installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It enables Pi-hole v6's `/etc/dnsmasq.d` loading, sets upstream DNS to `1.1.1.1` / `1.0.0.1`, and deploys custom dnsmasq drop-ins:

- **`02-pxe.conf`:** DHCP matching for BIOS/EFI x86_64 and Raspberry Pi MAC prefixes, TFTP root at `/opt/infra/pxe`, netboot.xyz boot files.
- **`05-raphael-dns.conf`:** Local resolution of `raphael.home` to `pihole` IP.

An `autossh` tunnel (`raphael-tunnel`) forwards port `8090` to `ai-master` for web runner access.

### Sandbox & Appliance Gotchas

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh` (never `local`) before running playbooks.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Communicates outbound over HTTPS (TCP 443) via `cloudflared` with Cloudflare Access Service Tokens.

### Storage & State Rules

Stateful databases (PostgreSQL for Immich, SQLite metadata) reside on dedicated persistent storage volumes—never inside disposable OS roots (`DIR-001`). Worker nodes boot via PXE/IaC and are fully disposable (`DIR-003`). Bulk media targets the SeaweedFS S3 role once active (`PRJ-002`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring all server configs in version-controlled files instead of manual setup |
| **STT** | Speech-to-Text—converting spoken audio into written text

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:06 AM EST.*
