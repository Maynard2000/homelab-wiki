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
| Sensory & RAG Hub | `orin-nano` (`192.168.1.41`) | STT `:8001`, TTS `:8880`, RAG `:8002` |
| Tier-1 Fast Tactician | `z170n` (`192.168.1.40`) | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.42`) | `llama-server` `:8080` (32B) |
| Edge / DNS / Gateway | `pihole` (`192.168.1.2`) | Pi-hole, Caddy, Tailscale, PXE |
| CI / Sandbox | `sandbox` (`192.168.1.22`) | `--check --diff` staging |
| Diskless Worker | `appliance` (`192.168.1.21`) | PXE Alpine, `distcc` |
| Diskless Worker | `worker-01` (`192.168.1.70`) | PXE Alpine worker |

### DNS & DHCP Ownership

`inventory.ini`, `scripts/render_network_truth.py`, and `playbooks/sync-network-truth.yml` are the **sole owners** of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to `playbooks/pihole.yml` or any service playbook. To add a subdomain or node, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy Reverse Proxy Ownership

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Never re-add Caddyfile tasks to `pihole.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale & Network Invariants

- Caddy runs `network_mode: host` (Pi-hole UI on `:8080`/`:8443`, `dns.listeningMode = ALL`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- `pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- Windows must have no stale persistent routes (`route print 192.168.1.*`).

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole v6, DHCP, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | DNS hosts, DHCP, `/etc/hosts` |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, docker-compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection |

### Pi-hole Playbook (`pihole.yml`)

The playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`, then configures:

- **Pi-hole v6 dnsmasq loading:** `pihole-FTL --config misc.etc_dnsmasq_d true`
- **Static [DHCP](/glossary#dhcp) reservations** for all 10 nodes (MAC → IP → hostname)
- **Upstream DNS:** `1.1.1.1` and `1.0.0.1`
- **PXE/TFTP:** `dnsmasq.d/02-pxe.conf` with `dhcp-boot` for BIOS and EFI x86_64 via `netboot.xyz`, Raspberry Pi MAC detection, and `tftp-root=/opt/infra/pxe`
- **Raphael DNS:** `dnsmasq.d/05-raphael-dns.conf` resolves `raphael.home` → `pihole` IP
- **Autossh tunnel:** `raphael-tunnel` forwards port `8090` to `ai-master`

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` runs concurrent health checks (8 workers) across all nodes from `inventory.json`. It monitors Tailscale status on `pihole` and sends push alerts if the `192.168.1.0/24` subnet route drops or `tailscaled` becomes unhealthy.

### Sandbox & Appliance Notes

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Use SSH connection (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.

### Remote Access

External clients connect via **Cloudflare Tunnel + Cloudflare Access** (HTTPS TCP 443 through `cloudflared`). Local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the

---
*Curated by Raphael from Git + RAG on 2026-12-23 02:25 PM EST.*
