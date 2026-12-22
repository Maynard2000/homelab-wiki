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
| `[control]` | `ai-master` (`192.168.1.20`) | FastAPI harness (`:8090`), tool registry, Ansible controller |
| `[sensory]` | `orin-nano` | STT (`:8001`), TTS (`:8880`), RAG/Qdrant (`:8002`/`:6333`) |
| `[tier1]` | `z170n` | `llama-server` 14B Coder (`:8080`), fast tool loops |
| `[tier2]` | `agx-orin` | `llama-server` 32B (`:8080`), vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS, Caddy proxy, Tailscale, PXE/TFTP |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | ARM64 staging, `--check --diff` dry runs |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, standalone edge worker |

### DNS & Ingress Ownership

DNS and DHCP truth is owned by **one pipeline only**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. These render Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. **Never** add `pihole-FTL --config dns.hosts` tasks to service playbooks like `pihole.yml` (`DIR-005`).

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent.

### Key Service Ports

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (faster-whisper) | `:8001` | `orin-nano` |
| RAG / Qdrant | `:8002` / `:6333` | `orin-nano` |
| TTS (Kokoro-82M) | `:8880` | `orin-nano` |
| LLM inference | `:8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `:8082` | `agx-orin` |
| Caddy / Pi-hole UI | `:8080` / `:8443` | `pihole` |

### Platform-Specific Quirks

- **`sandbox-pi`:** ARM64 — always verify container images support `linux/arm64`. Inventory must use `ansible_connection: ssh`, never `local`.
- **`appliance-pi`:** Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` for packages and `ansible.builtin.service` for service management.

---

## 3. Deployment & Wiring

### Playbook Execution Flow

1. **Network truth sync:** Update `inventory.ini` or `VHOSTS` in `render_network_truth.py`, then run `ansible-playbook playbooks/sync-network-truth.yml` to push DNS/DHCP records to Pi-hole.
2. **Service provisioning:** Run role-specific playbooks (e.g., `pihole.yml` for DNS, Caddy, PXE, and autossh tunnels).
3. **Caddy/HTTPS deploy:** Run `deploy-cloudflare-https.yml` to render Caddyfile and restart the Caddy container. Verify with `docker ps` (status `Up`) and `HTTP/2 200` on the target domain.
4. **Sandbox validation:** Always run `--check --diff` against `sandbox-pi` before touching production nodes.

### Tailscale & Remote Access

`pihole` advertises the full `192.168.1.0/24` subnet route via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External access uses **Cloudflare Tunnel + Cloudflare Access** with Service Tokens. Local LAN clients resolve internal domains via split-DNS on Pi-hole directly to Caddy.

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` reads `inventory.json`, fans out health checks to all nodes via a thread pool (8 workers), and returns consolidated status. It includes a **push notification alert** if Pi-hole's Tailscale subnet route drops or `tailscaled` becomes unhealthy.

### Systemd & Service Management

On `systemd`-based nodes (Ubuntu/Debian), services like `raphael-web`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server` run as systemd units. On `appliance-pi` (Alpine/OpenRC), services are managed via OpenRC init scripts and `ansible.builtin.service`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring all server configs in version-controlled files instead of manual edits |
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `raphael.home`) to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on the network |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:36 AM EST.*
