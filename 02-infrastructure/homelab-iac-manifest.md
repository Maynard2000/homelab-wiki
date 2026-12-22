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
| `[tier0]` | `orin-nano` | STT (`:8001`), TTS (`:8880`), RAG (`:8002`), Qdrant (`:6333`) |
| `[tier1]` | `z170n` | `llama-server` 14B Coder (`:8080`) |
| `[tier2]` | `agx-orin` | `llama-server` 32B (`:8080`), Vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS, Caddy proxy, Tailscale, PXE/TFTP |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | Ansible `--check --diff` staging |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, `apk` packages |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to service playbooks like `pihole.yml`. To add a subdomain, update `VHOSTS` in `render_network_truth.py` and run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Cloudflare Ingress

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside the playbook so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale Invariants

`pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. The `cluster_health.py` tool monitors this and sends a push notification if the subnet route drops or `tailscaled` becomes unhealthy.

---

## 3. Deployment, Wiring & Playbooks

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole v6, dnsmasq drop-ins, autossh tunnels, Docker |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP/hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, Docker Compose, Cloudflare tunnel |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection (idempotent) |

### Systemd & Service Units

On `ai-master`, the Raphael web runner operates as a systemd service (`raphael-web`) on port `8090`. On `orin-nano`, services include `raphael-router`, `raphael-stt`, `raphael-tts`, and `raphael-rag`. On `z170n` and `agx-orin`, `llama-server` runs as a systemd unit with `24,576` context, `q8_0` KV cache, and Flash Attention enabled.

### Sandbox & Appliance Pitfalls

- **`sandbox-pi` (`192.168.1.99`):** ARM64. Always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh` (never `local`) before running playbooks.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service` modules.

### Health Monitoring

The `cluster_health.py` tool reads `inventory.json`, fans out parallel health checks across all nodes (8 workers), and returns consolidated status. It specifically watches for Tailscale subnet-route failures on `pihole` and triggers push alerts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring all infrastructure state in version-controlled files rather than manual edits |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network |
| **VLAN** | Virtual Local Area Network — logical network segmentation; disabled here (`DIR-004`) for flat L2 connectivity |
| **L2** | Layer 2 (Data Link) — the OSI layer governing direct MAC-address communication on a local subnet |
| **STT** | Speech-to-Text — converting audio to written text (handled by `faster-whisper` on `orin-nano`) |
| **TTS** | Text-to-Speech — converting written text to spoken audio (handled by `Kokoro-82M` on `orin-nano`) |
| **RAG** | Retrieval-Augmented Generation — searching a vector database for relevant context before LLM inference |
| **VRAM** | Video RAM — dedicated memory on a GPU, used for model weights and KV cache |
| **KV Cache** | Key-Value Cache — stored attention state that speeds up repeated LLM inference |
| **PXE** | Preboot Execution Environment — booting a machine over the network via TFTP |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:40 AM EST.*
