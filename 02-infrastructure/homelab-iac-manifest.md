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
| CI / Staging Sandbox | `sandbox` (`192.168.1.22`) | Ansible `--check --diff` staging |
| Diskless PXE Worker | `appliance` (`192.168.1.21`) | Disposable Alpine Linux worker |
| Diskless PXE Worker | `worker-01` (`192.168.1.70`) | Disposable PXE-booted worker |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) are managed through a **strict single-owner pipeline**:

- `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`.
- **Never** add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.
- To add a new subdomain or node, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run `sync-network-truth.yml`.

### Caddy & Cloudflare HTTPS

- `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`.
- Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside the Caddyfile for idempotent route injection.

### Tailscale Networking

- `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- External clients connect via **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.
- `cluster_health.py` monitors Tailscale health and sends push alerts if the subnet route drops.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | DNS, DHCP, PXE/TFTP, autossh tunnels |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + Docker Compose |
| `alpine-mba-desktop.yml` | `alpine-mba` | Alpine MBA desktop config |

### PXE/TFTP Boot Chain

Pi-hole's dnsmasq config (`02-pxe.conf`) handles netboot:

- **x86 BIOS:** `netboot.xyz.kpxe` via TFTP from `pihole`
- **x86 EFI:** `netboot.xyz.efi` via TFTP from `pihole`
- **Raspberry Pi:** Custom `pxe-service` prompt, excluded from x86 boot tags

### Service Management

- **`ai-master`:** `raphael-web` systemd service runs `~/lab-runner/web.py` on `:8090`.
- **`orin-nano`:** `raphael-stt`, `raphael-tts`, `raphael-rag` systemd services.
- **`z170n` / `agx-orin`:** `llama-server` with `24,576` context, `q8_0` KV cache.
- **`pihole`:** `pihole-FTL` (native), Caddy (Docker Compose), `autossh` tunnels.
- **`appliance` / `sandbox`:** Alpine Linux uses **OpenRC** (no systemd); manage services with `ansible.builtin.service` and packages with `community.general.apk`.

### Guardrails & Lessons

- Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `sandbox-pi` (`192.168.1.99`).
- Always verify container images support `linux/arm64` for Raspberry Pi targets.
- After Caddyfile edits, trigger `docker restart caddy` and verify `docker ps` shows `Up` (not `Restarting`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code — declaring server configs in version-controlled files instead of manual setup |
| **STT** | Speech-to-Text — converting voice audio

---
*Curated by Raphael from Git + RAG on 2026-12-23 02:50 PM EST.*
