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
| `[tier0]` | `orin-nano` | STT (`:8001`), TTS (`:8880`), RAG/Qdrant (`:8002`/`:6333`) |
| `[tier1]` | `z170n` | `llama-server` 14B Coder (`:8080`), fast tool loops |
| `[tier2]` | `agx-orin` | `llama-server` 32B (`:8080`), vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS/DHCP, Caddy proxy, Tailscale gateway |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | ARM64 staging, `--check --diff` dry runs |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, standalone worker |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) records are **not** managed by service playbooks. The sole owners are:

1. `inventory.ini` — canonical host-to-IP mapping.
2. `scripts/render_network_truth.py` — generates Pi-hole `dns.hosts` and `dhcp.hosts` entries from the `VHOSTS` list.
3. `playbooks/sync-network-truth.yml` — pushes rendered truth to `pihole`.

To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

Caddy configuration lives at `/opt/infra/caddy/Caddyfile` on `pihole` and is owned exclusively by `deploy-cloudflare-https.yml`. Never add Caddyfile tasks to `playbooks/pihole.yml`.

### Key Service Ports

| Service | Host | Port | Protocol |
|:--|:--|:--|:--|
| Raphael Web UI | `ai-master` | `8090` | HTTP/HTTPS |
| faster-whisper STT | `orin-nano` | `8001` | HTTP |
| Kokoro TTS | `orin-nano` | `8880` | HTTP |
| Qdrant Vector DB | `orin-nano` | `6333` | HTTP |
| llama-server (T1/T2) | `z170n` / `agx-orin` | `8080` | HTTP |
| Pi-hole Web UI | `pihole` | `8080`/`8443` | HTTP/HTTPS |
| Caddy Reverse Proxy | `pihole` | `80`/`443` | HTTP/HTTPS |

---

## 3. Deployment & Wiring

### Playbook Execution Order

1. **`sync-network-truth.yml`** — always run first after inventory changes.
2. **`pihole.yml`** — installs Docker, Tailscale, autossh; deploys dnsmasq drop-ins (`02-pxe.conf`, `05-raphael-dns.conf`); enables Pi-hole v6 `/etc/dnsmasq.d` loading; configures upstream DNS (`1.1.1.1`, `1.0.0.1`).
3. **`deploy-cloudflare-https.yml`** — sole owner of Caddyfile and Docker Compose for the reverse proxy.
4. **`deploy-ee-kanban.yml`** — idempotent Kanban route injection using `# BEGIN/END ANSIBLE MANAGED` markers.

### Tailscale & Remote Access

`pihole` advertises the full `192.168.1.0/24` subnet route (`tailscale set --advertise-routes=192.168.1.0/24`). Caddy runs in `network_mode: host` to avoid Docker userland-proxy stalls for Tailscale subnet clients. External access uses **Cloudflare Tunnel + Cloudflare Access** with Service Tokens; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` reads `inventory.json`, fans out health checks across all nodes (8 concurrent threads), and fires a Pushover alert if `pihole`'s Tailscale subnet route drops or `tailscaled` becomes unhealthy.

### Sandbox & Appliance Caveats

- **`sandbox-pi` (`192.168.1.99`):** ARM64 — always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh`, never `local`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` for packages and `ansible.builtin.service` for service management.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring all server configs in version-controlled files instead of manual edits. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled by `faster-whisper`). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text (handled by `Kokoro-82M`). |
| **RAG** | Retrieval-Augmented Generation — searching a vector database for relevant context before sending a prompt to an LLM. |
| **VRAM** | Video RAM —

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:19 AM EST.*
