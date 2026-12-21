# Homelab Infrastructure-as-Code & Network Truth

## 1. Purpose & Architecture

The `homelab-iac` repository is the **single source of truth** for every node, service, DNS record, and reverse-proxy route in the homelab. Rather than hand-editing configs on individual machines, all state is declared in Ansible inventories, playbooks, and helper scripts, then committed to Git before execution. This enforces reproducible, auditable infrastructure.

The architecture is an **asymmetric 3-tier AI pipeline** orchestrated from a dedicated control plane:

- **Control Plane (`ai-master`):** Runs only lightweight Python/FastAPI routing, tool registries, and state management. Never hosts heavy model weights or vector databases.
- **Tier-0 Sensory & Memory Hub (`orin-nano`):** Handles speech-to-text, text-to-speech, and RAG (retrieval-augmented generation) vector search.
- **Tier-1 Fast Tactician (`z170n`):** Executes rapid coding and tool-calling loops on discrete GPU VRAM.
- **Tier-2 Deep Strategist (`agx-orin`):** Handles complex multi-file reasoning and architecture diagnostics.
- **Edge & Gateway (`pihole`):** DNS, DHCP, reverse proxy, and Tailscale HTTPS gateway.

All nodes sit on a **flat Layer 2 subnet** (`192.168.1.0/24`) with static DHCP reservations. The Goalake 9-port switch (8× 2.5GbE + 1× 10GbE SFP+) connects everything, and its VLAN toggle must remain **OFF** (`DIR-004`) so all cluster nodes communicate freely.

---

## 2. Configuration & Components

### Inventory (`inventory.ini`)

The inventory is organized into Ansible groups that map directly to node roles:

| Group | Hostname (`IP`) | Role |
|:--|:--|:--|
| `[control]` | `ai-master` (`192.168.1.20`) | Control plane, Ansible controller |
| `[infra]` | `pihole` (`192.168.1.2`) | DNS, DHCP, Caddy, PXE |
| `[infra]` | `infra-pi-01` (`192.168.1.10`) | Infrastructure Pi |
| `[appliances]` | `appliance` (`192.168.1.21`) | Standalone dev appliance |
| `[appliances]` | `sandbox` (`192.168.1.22`) | CI staging, `--check --diff` |
| `[compute]` | `z170n` (`192.168.1.40`) | Tier-1 fast GPU inference |
| `[compute]` | `orin-nano` (`192.168.1.41`) | Tier-0 STT/TTS/RAG hub |
| `[compute]` | `agx-orin` (`192.168.1.42`) | Tier-2 deep reasoning |
| `[compute]` | `thinkpad-p53` (`192.168.1.43`) | Compute node (WoL) |
| `[workers]` | `worker-01` (`192.168.1.70`) | Disposable PXE worker |

Each host entry carries `ansible_host`, `target_ip`, `ansible_user`, and `mac` (for WoL/PXE). Global vars in `[all:vars]` set the SSH private key path, Python interpreter discovery, and SSH common args.

### Hardware Profiles

Per-node hardware specs live in `~/homelab-iac/hardware/<hostname>.yaml`. The `lab-runner/hw_profile_loader.py` module reads these YAML files to populate the web dashboard with CPU, board, and quirk details.

### Network Truth Pipeline

DNS and DHCP records are **never** managed by individual service playbooks. The exclusive ownership chain is:

1. **`inventory.ini`** — defines hosts, IPs, and MACs.
2. **`scripts/render_network_truth.py`** — contains the `VHOSTS` dictionary mapping hostnames to DNS entries.
3. **`playbooks/sync-network-truth.yml`** — pushes rendered records to Pi-hole's `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`.

To add a new node or subdomain, update `VHOSTS` or `inventory.ini`, then run the sync playbook. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml`.

### Caddy & Cloudflare Ownership

The `deploy-cloudflare-https.yml` playbook is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside the playbook so that `deploy-ee-kanban.yml` remains idempotent and never creates duplicate `@matcher` blocks.

---

## 3. Deployment & Wiring

### Key Ports & Services

| Node | Port | Service |
|:--|:--|:--|
| `ai-master` | `:8090` | FastAPI/Uvicorn web UI (`web.py`) |
| `orin-nano` | `:8001` | STT — `faster-whisper` |
| `orin-nano` | `:8880` | TTS — `Kokoro-82M` + DSP |
| `orin-nano` | `:8002` / `:6333` | RAG embed + Qdrant |
| `z170n` | `:8080` | `llama-server` (14B coder) |
| `agx-orin` | `:8080` | `llama-server` (32B) |
| `agx-orin` | `:8082` | Vision (on-demand socket) |
| `pihole` | `:80` / `:443` | Caddy reverse proxy |
| `pihole` | `:8080` / `:8443` | Pi-hole web UI |

### Tailscale & Remote Access

Caddy runs in `network_mode: host` on `pihole` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. The `pihole` node advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. External clients connect through **Cloudflare Tunnel + Cloudflare Access** with Service Tokens over HTTPS (TCP 443). Local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.

### Playbook Execution Flow

1. **Edit** `inventory.ini` or `scripts/render_network_truth.py`.
2. **Commit** changes to Git for audit trail.
3. **Run** `ansible-playbook playbooks/sync-network-truth.yml` to push DNS/DHCP.
4. **Run** `deploy-cloudflare-https.yml` to update Caddy routes.
5. **Verify** with `docker ps` (expect `Up`, not `Restarting`) and `HTTP/2 200` on the target domain.
6. **Staging:** Use `sandbox` (`192.168.1.22`) for `--check --diff` dry runs before applying to production nodes.

### Guardrails Summary

- **Never** add DNS host tasks to service playbooks — only `sync-network-truth.yml` owns DNS.
- **Never** re-add Caddyfile or docker-compose tasks to `playbooks/pihole.yml` — only `deploy-cloudflare-https.yml` owns Caddy.
- **Never** enable the VLAN toggle on

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:10 AM EST.*
