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
| Edge / DNS / Gateway | `pihole` (`192.168.1.2`) | Pi-hole FTL, Caddy, Tailscale, PXE/TFTP |
| CI / Staging Sandbox | `sandbox` (`192.168.1.22`) | `--check --diff` staging target |
| Diskless PXE Workers | `appliance` (`192.168.1.21`) | Disposable Alpine Linux workers |
| Diskless PXE Workers | `worker-01` (`192.168.1.70`) | Disposable Alpine Linux workers |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) are managed through a **strict single-owner pipeline**:

- `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`.
- **Never** add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.
- To add a new subdomain or node, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:
  ```bash
  ansible-playbook playbooks/sync-network-truth.yml
  ```

### Caddy & HTTPS Ownership

- `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`.
- Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside `deploy-cloudflare-https.yml` so `deploy-ee-kanban.yml` remains idempotent.

### Tailscale Invariants

- `pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- Windows clients must have no stale persistent routes (`route print 192.168.1.*`).
- External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, DHCP, PXE/TFTP, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render & push DNS/DHCP truth |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `alpine-mba-desktop.yml` | `alpine-mba` | Alpine MBA desktop provisioning |

### Pi-hole Service Configuration

The `pihole.yml` playbook configures Pi-hole v6 with:

- **Static DHCP reservations** for all cluster nodes via `pihole-FTL --config dhcp.hosts`.
- **Upstream DNS** set to Cloudflare (`1.1.1.1`, `1.0.0.1`).
- **dnsmasq drop-ins** for PXE boot (`02-pxe.conf`) and Raphael DNS (`05-raphael-dns.conf`).
- **Autossh tunnels** forwarding `:8090` from `ai-master` through `pihole`.
- **Packages installed:** `autossh`, `docker.io`, `docker-compose`, `tailscale`.

### PXE/TFTP Boot

Pi-hole's dnsmasq serves PXE boot files from `/opt/infra/pxe`:

- **x86 BIOS:** `netboot.xyz.kpxe`
- **x86 EFI:** `netboot.xyz.efi`
- **Raspberry Pi:** Custom boot prompt via MAC-prefix matching (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`).

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks across all nodes (8-thread pool). It reads `inventory.json` for live node addresses and sends push notifications if `pihole` Tailscale subnet routes drop.

### Sandbox & Appliance Notes

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no

---
*Curated by Raphael from Git + RAG on 2026-12-23 03:23 PM EST.*
