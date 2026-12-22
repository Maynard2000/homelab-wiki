# Homelab Infrastructure-as-Code, Networking & Services

## 1. Purpose & Architecture

The `homelab-iac` repository is the **single source of truth** for every node, service, DNS record, and reverse-proxy route in the homelab. Rather than hand-editing configs on individual machines, all state is declared in Ansible inventories, playbooks, and helper scripts, then committed to Git before execution. This enforces reproducible, auditable infrastructure.

The architecture is an **asymmetric 3-tier AI pipeline** orchestrated from a dedicated control plane:

- **Control Plane (`ai-master`):** Runs only lightweight Python/FastAPI routing (`~/lab-runner/web.py` on `:8090`), tool registries, and state management. Never hosts heavy model weights or vector databases.
- **Tier-0 Sensory & Memory Hub (`orin-nano`):** Handles STT (`:8001`), TTS (`:8880`), and RAG vector search (`:8002` / Qdrant `:6333`).
- **Tier-1 Fast Tactician (`z170n`):** Executes rapid coding and tool-calling loops on discrete GPU VRAM (`Qwen2.5-Coder-14B` on `:8080`).
- **Tier-2 Deep Strategist (`agx-orin`):** Handles complex multi-file reasoning and architecture diagnostics (`Qwen2.5-32B` on `:8080`).
- **Edge & Gateway (`pihole`):** DNS, DHCP, PXE/TFTP, Caddy reverse proxy, and Tailscale HTTPS gateway.

All nodes sit on a **flat Layer 2 subnet** (`192.168.1.0/24`) with static DHCP reservations. The Goalake 9-port switch (8× 2.5GbE + 1× 10GbE SFP+) connects everything, and its VLAN toggle must remain **OFF** (`DIR-004`) so all cluster nodes communicate freely.

---

## 2. Configuration & Components

### Inventory & Node Registry

The inventory is organized into Ansible groups that map directly to node roles. Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` (`DIR-006`).

| Node / Role | Hostname (`IP`) | Primary Responsibilities |
|---|---|---|
| Control Plane | `ai-master` | Raphael web runner, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | STT, TTS, Qdrant, FastEmbed, NFS |
| Tier-1 Fast Tactician | `z170n` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, vision/ML offload |
| Infra / DNS / PXE | `pihole` | Pi-hole FTL, Caddy, Tailscale, PXE |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | Ansible `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, `cloudflared` |

> **Note:** Rescued hardware may be swapped at any time (`DIR-008`). Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `sandbox-pi`.

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks. To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Tailscale Invariants

- `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `docker-compose.yml`.
- Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- `pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers in `deploy-cloudflare-https.yml` so `deploy-ee-kanban.yml` stays idempotent.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, Caddy, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP/hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose ownership |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection (idempotent) |

### Pi-hole Service Configuration

The `pihole.yml` playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`, then:

1. Enables Pi-hole v6 loading of `/etc/dnsmasq.d` via `pihole-FTL --config misc.etc_dnsmasq_d true`.
2. Sets upstream DNS to `1.1.1.1` and `1.0.0.1`.
3. Deploys custom dnsmasq drop-ins (`02-pxe.conf` for PXE/TFTP boot, `05-raphael-dns.conf` for Raphael DNS).
4. Creates `/opt/infra` directory structure for Caddy and tunnel state.
5. Sets up `autossh` tunnels (e.g., `raphael-tunnel` forwarding port `8090` to `ai-master`).

### Port Map

| Service | Port | Node |
|---|---|---|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (faster-whisper) | `:8001` | `orin-nano` |
| RAG API | `:8002` | `orin-nano` |
| Qdrant Vector DB | `:6333` | `orin-nano` |
| TTS (Kokoro-82M) | `:8880` | `orin-nano` |
| LLM Inference | `:8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `:8082` | `agx-orin` |
| Pi-hole Web UI | `:8080`/`:8443` | `pihole` |
| Caddy Reverse Proxy | `:80`/`:443` | `pihole` |

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` reads `inventory.json`, fans out health checks across all nodes using a thread pool (8 workers), and returns consolidated status. It includes alerting logic: if `pihole` reports `tailscale: unhealthy`, a push notification fires warning that the `192.168.1.0/24` subnet route has dropped.

### Appliance-Specific Notes

`appliance-pi` runs **Alpine Linux** with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service` modules. Always verify container images support `linux/arm64

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:57 AM EST.*
