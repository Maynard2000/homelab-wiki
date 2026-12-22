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
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging target |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, `apk` |

### DNS & Ingress Ownership

DNS and DHCP records are owned by **one pipeline only**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. These are the sole writers of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` on `pihole`. Service playbooks (e.g., `pihole.yml`) must **never** add `pihole-FTL --config dns.hosts` tasks directly.

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale & Remote Access

`pihole` advertises the full `192.168.1.0/24` subnet route via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External clients connect via **Cloudflare Tunnel + Cloudflare Access** with Service Tokens.

### Health Monitoring

The `cluster_health.py` tool (`lab-runner/tools/`) reads `inventory.json`, fans out parallel health checks (8 threads), and returns per-node status. It specifically watches for `pihole` Tailscale unhealthy states and fires a Pushover alert if the `192.168.1.0/24` subnet route drops.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole v6, dnsmasq drop-ins, autossh, Docker |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent) |

### Pi-hole Playbook Details

`pihole.yml` installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It enables Pi-hole v6's `/etc/dnsmasq.d` loading, sets upstream DNS to `1.1.1.1` and `1.0.0.1`, and deploys custom dnsmasq drop-ins including PXE/TFTP boot support (`02-pxe.conf`) and Raphael DNS (`05-raphael-dns.conf`). An `autossh` tunnel forwards port `8090` back to `ai-master` for the Raphael web runner.

### Platform-Specific Notes

- **`sandbox-pi` (`192.168.1.99`):** ARM64. Always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh` (never `local`) before running playbooks.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service` modules.

### Port Map

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `8090` | `ai-master` |
| STT (Whisper) | `8001` | `orin-nano` |
| RAG / Qdrant | `8002` / `6333` | `orin-nano` |
| TTS (Kokoro) | `8880` | `orin-nano` |
| LLM Inference | `8080` | `z170n`, `agx-orin` |
| Vision (VL) | `8082` | `agx-orin` |
| Pi-hole Web | `8080`/`8443` | `pihole` |
| Caddy Proxy | `80`/`443` | `pihole` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring all server configs in version-controlled files instead of manual edits. |
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `raphael.home`) into IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:16 AM EST.*
