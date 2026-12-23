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
| Control Plane | `ai-master` | FastAPI `:8090`, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | STT `:8001`, TTS `:8880`, RAG `:8002` |
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (14B) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080` (32B) |
| Edge / DNS / Gateway | `pihole` | Pi-hole, Caddy, Tailscale, PXE |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to service playbooks like `pihole.yml`.

Caddy configuration (`/opt/infra/caddy/Caddyfile`) is owned exclusively by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale & Remote Access

`pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` to avoid Docker userland-proxy stalls. External clients connect via Cloudflare Tunnel + Cloudflare Access; local LAN clients resolve internal domains through split-DNS on `pihole` directly to Caddy.

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` runs concurrent health checks (8-thread pool) across all nodes listed in `inventory.json`. It monitors Tailscale status on `pihole` and sends push alerts if the subnet route `192.168.1.0/24` drops or `tailscaled` becomes unhealthy.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, dnsmasq, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP/hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + docker-compose |

### Pi-hole Service Configuration

`pihole.yml` installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It enables Pi-hole v6's `/etc/dnsmasq.d` loading, configures upstream DNS (`1.1.1.1`, `1.0.0.1`), and deploys custom dnsmasq drop-ins for PXE boot (BIOS/EFI detection, Raspberry Pi MAC matching) and Raphael DNS routing.

### Systemd & Service Management

- **`ai-master`:** `raphael-web` systemd service runs `~/lab-runner/web.py` on `:8090`.
- **`orin-nano`:** `raphael-stt`, `raphael-tts`, `raphael-rag` systemd units.
- **`z170n` / `agx-orin`:** `llama-server` systemd services on `:8080`.
- **`pihole`:** `pihole-FTL` (DNS), Caddy (Docker container), `autossh` tunnels.
- **`appliance-pi`:** Alpine Linux uses **OpenRC** (`ansible.builtin.service`), not systemd.

### Sandbox & Appliance Rules

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Inventory must use `ansible_connection: ssh` (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC. Use `community.general.apk` for packages and `ansible.builtin.service` for services.

### Post-Deploy Verification

After Caddyfile edits: run `docker restart caddy`, then verify `docker ps` shows `Up` (not `Restarting`) and confirm `HTTP/2 200` on the target domain.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring servers, networks, and services in version-controlled files rather than manual setup. |
| **STT** | Speech-to-Text — converting spoken audio into written text (handled by `faster-whisper` on `orin-nano`). |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text (handled by `Kokoro-82M` on `orin-nano`). |
| **RAG** | Retrieval-Augmented Generation — searching a vector database for relevant context before sending a prompt to an LLM. |
| **PXE** | Preboot eXecution Environment — booting a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol —

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:54 PM EST.*
