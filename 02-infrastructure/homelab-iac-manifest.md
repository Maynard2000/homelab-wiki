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

Caddy configuration lives at `pihole:/opt/infra/caddy/Caddyfile` and is **solely managed** by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so `deploy-ee-kanban.yml` remains idempotent.

### Platform-Specific Quirks

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`). Use `community.general.apk` and `ansible.builtin.service`.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, dnsmasq, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP/hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddy + Docker Compose |

### Ports & Services on `pihole`

- **Pi-hole FTL:** DNS on `:53`, web UI on `:8080`/`:8443` (`dns.listeningMode = ALL`).
- **Caddy:** `network_mode: host`—required so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- **Tailscale:** Must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- **PXE/TFTP:** dnsmasq drop-in `02-pxe.conf` serves `netboot.xyz.kpxe`/`.efi` from `/opt/infra/pxe`.
- **Autossh:** Tunnels port `8090` back to `ai-master` for Raphael web runner access.

### Health Monitoring

The `cluster_health.py` tool runs concurrent health checks across all inventory nodes (8-thread pool). It specifically monitors `pihole` for Tailscale health—if `tailscale: unhealthy` is detected or the `192.168.1.0/24` subnet route drops, it fires a push notification alert.

### Post-Deploy Verification

After Caddyfile edits: run `docker restart caddy`, then verify `docker ps` shows `Up` (not `Restarting`) and confirm `HTTP/2 200` on the target domain. After network-truth syncs, confirm Pi-hole resolves new hostnames locally.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring servers, networks, and services in version-controlled files rather than manual setup. |
| **STT** | Speech-to-Text—converting spoken audio into written text (handled by `faster-whisper` on `orin-nano`). |
| **TTS** | Text-to-Speech—synthesizing spoken audio from text (handled by `Kokoro-82M` on `orin-nano`). |
| **RAG** | Retrieval-Augmented Generation—fetching relevant documents from a vector database before sending context to an LLM. |
| **PXE** | Preboot Execution Environment—booting a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol—a simple file-transfer protocol used by PXE to deliver boot images. |
| **DNS** | Domain Name System—translating human-readable hostnames (e.g., `raphael.home`) into IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigning IP addresses to devices on a network. |
| **VLAN** | Virtual Local Area Network—logically segmenting a physical network; disabled here to keep all nodes on one flat subnet. |
| **SFP+** | Small Form-Factor Pluggable Plus—a 10 Gigabit fiber/copper transceiver slot for high-speed networking. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:52 AM EST.*
