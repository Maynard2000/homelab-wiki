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
| `[tier1]` | `z170n` | `llama-server` Qwen2.5-Coder-14B (`:8080`) |
| `[tier2]` | `agx-orin` | `llama-server` Qwen2.5-32B (`:8080`), Vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS, Caddy proxy, Tailscale, PXE/TFTP |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | ARM64 staging, `--check --diff` dry runs |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, standalone worker |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) records and [DHCP](/glossary#dhcp) reservations are **not** managed by service playbooks. The sole owners are:

1. `inventory.ini` — canonical host list
2. `scripts/render_network_truth.py` — generates Pi-hole `dns.hosts` and `dhcp.hosts` entries from the `VHOSTS` dictionary
3. `playbooks/sync-network-truth.yml` — pushes rendered truth to `pihole`

To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

**Never** add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.

### Caddy & HTTPS Ownership

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. After any `Caddyfile` edit, trigger `docker restart caddy` and verify `docker ps` shows `Up` (not `Restarting`).

### Tailscale Invariants

`pihole` must advertise the full subnet:

```bash
tailscale set --advertise-routes=192.168.1.0/24
```

The `cluster_health.py` tool monitors this continuously and sends a Pushover alert if `tailscaled` becomes unhealthy or the subnet route drops.

---

## 3. Deployment & Wiring

### Key Ports

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (faster-whisper) | `:8001` | `orin-nano` |
| RAG API | `:8002` | `orin-nano` |
| Qdrant Vector DB | `:6333` | `orin-nano` |
| TTS (Kokoro-82M) | `:8880` | `orin-nano` |
| LLM Inference | `:8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `:8082` | `agx-orin` |
| Pi-hole Web UI | `:8080`/`:8443` | `pihole` |
| Caddy Reverse Proxy | `:80`/`:443` | `pihole` |

### Playbook Execution Order

1. **Network truth sync** — `playbooks/sync-network-truth.yml` (DNS/DHCP)
2. **Pi-hole base** — `playbooks/pihole.yml` (packages, dnsmasq drop-ins, autossh tunnels, `/opt/infra` structure)
3. **Caddy/HTTPS** — `playbooks/deploy-cloudflare-https.yml` (Caddyfile, docker-compose)
4. **Service-specific** — individual role playbooks for `ai-master`, `orin-nano`, `z170n`, `agx-orin`

### Systemd & Init Systems

Most nodes run `systemd`. The `appliance-pi` is an exception: it runs **Alpine Linux with OpenRC** (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management on that node.

### Sandbox Rules

- `sandbox-pi` (`192.168.1.99`): ARM64 — always verify container images support `linux/arm64`.
- Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against `sandbox-pi`.

### Health Monitoring

`lab-runner/tools/cluster_health.py` reads `inventory.json`, fans out health checks to all nodes via a thread pool (8 workers), and returns consolidated status. It specifically watches for Tailscale subnet-route loss on `pihole` and fires Pushover alerts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring server configs in version-controlled files instead of manual edits |
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `raphael.home`) to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on the network

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:24 PM EST.*
