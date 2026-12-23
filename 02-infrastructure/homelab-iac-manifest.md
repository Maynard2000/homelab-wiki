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
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080` (32B) |
| Edge / DNS / Gateway | `pihole` | Pi-hole, Caddy, Tailscale, PXE |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks.

Caddy configuration lives at `pihole:/opt/infra/caddy/Caddyfile`, owned exclusively by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale & Remote Access

`pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` to avoid Docker `userland-proxy` stalls. External clients connect via Cloudflare Tunnel + Cloudflare Access; local LAN clients resolve internal domains through split-DNS on `pihole` directly to Caddy.

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` runs concurrent health checks (8-thread pool) across all nodes listed in `inventory.json`. It sends a Pushover alert if `pihole`'s Tailscale subnet route drops or `tailscaled` becomes unhealthy.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, dnsmasq, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP/hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + docker-compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent) |

### Pi-hole Service Configuration

`pihole.yml` installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It enables Pi-hole v6's `/etc/dnsmasq.d` loading, sets upstream DNS to `1.1.1.1` / `1.0.0.1`, and deploys custom dnsmasq drop-ins for PXE boot (BIOS/EFI matching, Raspberry Pi MAC detection) and Raphael DNS resolution.

### Sandbox & Appliance Pitfalls

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.

### Post-Deploy Verification

After Caddyfile edits: `docker restart caddy`, then confirm `docker ps` shows `Up` (not `Restarting`) and `HTTP/2 200` on the target domain. After network-truth sync: verify `pihole` resolves new hostnames and Tailscale routes remain advertised.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring servers, networks, and services in version-controlled files rather than manual setup. |
| **DNS** | Domain Name System—translates human-readable hostnames (e.g., `wiki.home`) into IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **PXE** | Preboot Execution Environment—booting a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol—simple file transfer used by PXE to deliver boot images. |
| **STT** | Speech-to-Text—converting spoken audio into written text (handled by `faster-whisper`). |
| **TTS** | Text-to-Speech—synthesizing spoken audio from written text (handled by `Kokoro-82M`). |
| **RAG** | Retrieval-Augmented Generation—fetching relevant documents from a vector database to ground LLM answers. |
| **VRAM** | Video RAM—dedicated memory on a GPU, separate from system RAM. |
| **SFP+** | Small Form-factor Pluggable Plus—a 10 GbE fiber/copper transceiver slot on networking gear. |
| **VLAN** | Virtual Local Area Network—logically

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:40 PM EST.*
