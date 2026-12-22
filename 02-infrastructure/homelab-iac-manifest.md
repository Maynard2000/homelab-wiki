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
| `[sensory]` | `orin-nano` | STT (`:8001`), TTS (`:8880`), RAG (`:8002`/`:6333`) |
| `[tier1]` | `z170n` | `llama-server` 14B Coder (`:8080`) |
| `[tier2]` | `agx-orin` | `llama-server` 32B (`:8080`), Vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS, Caddy proxy, Tailscale gateway |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | ARM64 staging, `--check --diff` dry runs |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, standalone worker |

### DNS & Reverse-Proxy Ownership

DNS and DHCP records are owned by **exactly one pipeline**: `inventory.ini` → `scripts/render_network_truth.py` → `playbooks/sync-network-truth.yml`. This playbook is the sole writer of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` on `pihole`. Service playbooks (e.g., `pihole.yml`) must **never** add `pihole-FTL --config dns.hosts` tasks.

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. The `deploy-ee-kanban.yml` playbook appends routes idempotently using `# BEGIN/END ANSIBLE MANAGED` markers to avoid duplicate `@matcher` blocks.

### Key Service Ports

| Service | Host | Port | Protocol |
|:--|:--|:--|:--|
| Raphael Web UI | `ai-master` | `8090` | HTTP/FastAPI |
| STT (Whisper) | `orin-nano` | `8001` | HTTP |
| TTS (Kokoro) | `orin-nano` | `8880` | HTTP |
| Qdrant Vector DB | `orin-nano` | `6333` | HTTP/gRPC |
| LLM Inference | `z170n` / `agx-orin` | `8080` | HTTP |
| Caddy Reverse Proxy | `pihole` | `80`/`443` | HTTP/HTTPS |
| Pi-hole Admin | `pihole` | `8080`/`8443` | HTTP/HTTPS |

---

## 3. Deployment & Wiring

### Playbook Execution Order

1. **Network truth sync:** `ansible-playbook playbooks/sync-network-truth.yml` — pushes DNS/DHCP records to Pi-hole.
2. **Service provisioning:** Run role-specific playbooks (`pihole.yml`, etc.) to install packages, deploy configs, and enable services.
3. **Caddy & Cloudflare:** `deploy-cloudflare-https.yml` deploys the Caddyfile and restarts the container. Always verify with `docker ps` (status `Up`, not `Restarting`) and confirm `HTTP/2 200` on the target domain.

### Systemd & Init Systems

Most nodes run **systemd**-managed services (`raphael-web`, `raphael-router`, `llama-server`). The `appliance-pi` is an exception: it runs **Alpine Linux with OpenRC** (no `systemd`), using `community.general.apk` for packages and `ansible.builtin.service` for service management.

### Tailscale & Remote Access

`pihole` advertises the `192.168.1.0/24` subnet route via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External access flows through **Cloudflare Tunnel + Cloudflare Access** with Service Tokens. The `cluster_health.py` tool monitors Tailscale health and sends push alerts if the subnet route drops.

### Sandbox Rules

Before running playbooks against `sandbox-pi` (`192.168.1.99`), always verify `ansible_connection` is set to `ssh` (never `local`). Container images must support `linux/arm64`. Use `--check --diff` for dry runs before committing changes to production nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring all server configs in version-controlled files rather than manual edits |
| **DNS** | Domain Name System — translates hostnames (e.g., `raphael.home`) to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on the network |
| **VLAN** | Virtual LAN — logical network segmentation; disabled here so all nodes share one flat subnet |
| **STT** | Speech-to-Text — converting voice audio into written text (handled by Whisper on `orin-nano`) |
| **TTS** | Text-to-Speech — converting written text into spoken audio (handled by Kokoro on `orin-nano`) |
| **RAG** | Retrieval-Augmented Generation — searching a vector database for relevant context before sending it to an LLM |
| **VRAM** | Video RAM — dedicated memory on a GPU, used for fast model inference |
| **PXE** | Preboot

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:58 AM EST.*
