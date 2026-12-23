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
| Sensory & RAG Hub | `orin-nano` (`192.168.1.41`) | STT `:8001`, TTS `:8880`, Qdrant `:6333` |
| Tier-1 Fast Tactician | `z170n` (`192.168.1.40`) | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.42`) | `llama-server` `:8080` (32B), Vision `:8082` |
| Edge / DNS / PXE | `pihole` (`192.168.1.2`) | Pi-hole FTL, Caddy, Tailscale, TFTP |
| CI / Sandbox | `sandbox` (`192.168.1.22`) | `--check --diff` staging target |
| Diskless Worker | `appliance` (`192.168.1.21`) | PXE-booted Alpine, `distcc` |
| Diskless Worker | `worker-01` (`192.168.1.70`) | PXE-booted Alpine worker |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to service playbooks like `pihole.yml` (`DIR-007`).

Caddy configuration is owned exclusively by `deploy-cloudflare-https.yml`, which manages `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so `deploy-ee-kanban.yml` remains idempotent.

### Tailscale & Remote Access

`pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. External clients connect through **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet. The `cluster_health.py` tool monitors Tailscale health and sends push alerts if the subnet route drops.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole FTL, DHCP reservations, PXE/TFTP, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render & push DNS/DHCP/hosts truth |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, Docker Compose, Cloudflare tunnel |
| `deploy-agent-harness.yml` | `ai-master` | Deploy Raphael FastAPI harness |

### Pi-hole Configuration (`pihole.yml`)

The playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It configures Pi-hole v6 static DHCP reservations via `pihole-FTL --config dhcp.hosts`, sets upstream DNS to `1.1.1.1` / `1.0.0.1`, and deploys dnsmasq drop-in configs for PXE boot (`02-pxe.conf`) and Raphael DNS (`05-raphael-dns.conf`). An `autossh` tunnel forwards port `8090` back to `ai-master` for remote Raphael access.

### Systemd & Service Patterns

- **`ai-master`:** `raphael-web` systemd service runs `web.py` on `:8090`.
- **`orin-nano`:** `raphael-stt`, `raphael-tts`, `raphael-rag`, and `raphael-router` run as independent systemd units.
- **`z170n` / `agx-orin`:** `llama-server` managed via systemd; `agx-orin` also has an on-demand `Qwen2.5-VL-7B` socket on `:8082`.
- **`pihole`:** Caddy runs in Docker with `network_mode: host` (ports `:8080`/`:8443`) to avoid Docker `userland-proxy` stalls with Tailscale subnet routing.

### Sandbox & Appliance Caveats

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH, never `local`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` and `ansible.builtin.service` modules.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring all server configs in version-controlled files instead of manual setup. |
| **STT** | Speech-to-Text—converting spoken audio into written text (handled by `faster-whisper` on `orin-nano`). |
| **TTS** | Text-to-Speech

---
*Curated by Raphael from Git + RAG on 2026-12-23 05:30 PM EST.*
