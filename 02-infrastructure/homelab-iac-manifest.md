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
| CI / Staging Sandbox | `sandbox-pi` | `--check --diff` staging |
| Diskless PXE Workers | `appliance-pi` | Alpine Linux, `distcc` |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. To add a subdomain, update `VHOSTS` in the render script or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

Caddy configuration (`/opt/infra/caddy/Caddyfile`) is **solely owned** by `deploy-cloudflare-https.yml`. Never re-add Caddyfile tasks to `playbooks/pihole.yml`.

### Pi-hole Service Configuration

The `pihole.yml` playbook deploys:

- **Upstream DNS:** `1.1.1.1` and `1.0.0.1`
- **dnsmasq drop-ins:** PXE boot (`02-pxe.conf`) and Raphael DNS (`05-raphael-dns.conf`)
- **Packages:** `autossh`, `docker.io`, `docker-compose`, `tailscale`
- **Autossh tunnels:** `raphael-tunnel` forwarding port `8090` to `ai-master`

### Sandbox & Appliance Caveats

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` and `ansible.builtin.service`.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, Caddy, PXE, tunnels |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP hosts |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route (idempotent) |

### Port Map

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (Whisper) | `:8001` | `orin-nano` |
| RAG API | `:8002` | `orin-nano` |
| Qdrant Vector DB | `:6333` | `orin-nano` |
| TTS (Kokoro) | `:8880` | `orin-nano` |
| LLM Inference | `:8080` | `z170n`, `agx-orin` |
| Pi-hole Web UI | `:8080`/`:8443` | `pihole` |

### Tailscale & Remote Access

`pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. External clients connect via Cloudflare Tunnel + Cloudflare Access; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy.

### Health Monitoring

The `cluster_health.py` tool runs concurrent health checks across all inventory nodes. It specifically monitors `pihole` for Tailscale subnet route drops and sends push notifications if `tailscaled` becomes unhealthy.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring infrastructure in version-controlled files rather than manual setup |
| **DNS** | Domain Name System—translates hostnames to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol—assigns IP addresses to devices on a network |
| **PXE** | Preboot Execution Environment—booting a machine over the network instead of local storage |
| **TFTP** | Trivial File Transfer Protocol—simple file transfer used for PXE boot files |
| **STT** | Speech-to-Text—transcribing audio into written text |
| **TTS** | Text-to-Speech—synthesizing spoken audio from text |
| **RAG** | Retrieval-Augmented Generation—fetching relevant documents before LLM inference |
| **VRAM** | Video RAM—dedicated memory on a GPU |
| **SFP+** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:58 AM EST.*
