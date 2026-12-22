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
| Edge / DNS / PXE | `pihole` | Pi-hole, Caddy, Tailscale, TFTP |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add DNS host tasks to service playbooks like `pihole.yml`.

Caddy configuration lives at `pihole:/opt/infra/caddy/Caddyfile` and is **solely managed** by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale & Remote Access

`pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains through split-DNS on `pihole` directly to Caddy.

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks (8-thread pool) across all nodes listed in `inventory.json`. It detects Tailscale subnet-route failures on `pihole` and fires push notifications via `send_push_sync`.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, PXE/TFTP, autossh |
| `sync-network-truth.yml` | `pihole` | DNS/DHCP/hosts sync |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent) |

### Pi-hole Service Configuration

`pihole.yml` deploys custom dnsmasq drop-ins to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`:** DHCP matching for BIOS/EFI clients, Raspberry Pi MAC detection, TFTP boot from `/opt/infra/pxe` using `netboot.xyz`.
- **`05-raphael-dns.conf`:** Local DNS resolution for `raphael.home`.

Upstream DNS is set to Cloudflare (`1.1.1.1`, `1.0.0.1`). The playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`, then establishes an autossh tunnel from `pihole` to `ai-master:8090` for Raphael web access.

### Sandbox & Appliance Pitfalls

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh` (never `local`) before running playbooks.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service` modules.

### Post-Deploy Verification

After Caddyfile edits: run `docker restart caddy`, then verify `docker ps` shows `Up` (not `Restarting`) and confirm `HTTP/2 200` on the target domain. After network-truth syncs, confirm Pi-hole resolves new hostnames from a LAN client.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring all infrastructure in version-controlled files rather than manual setup. |
| **STT** | Speech-to-Text—converting voice audio into written text (handled by `faster-whisper` on `orin-nano`). |
| **TTS** | Text-to-Speech—synthesizing spoken audio from text (handled by `Kokoro-82M` on `orin-nano`). |
| **RAG** | Retrieval-Augmented Generation—searching a vector database for relevant context before sending a prompt to an LLM. |
| **PXE** | Preboot eXecution Environment—booting a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol—a simple file-transfer protocol used by PXE to deliver boot images. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigning IP addresses to devices on

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:29 PM EST.*
