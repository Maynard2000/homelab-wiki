# Homelab Infrastructure-as-Code, Networking & Services

## 1. Purpose & Architecture

The `homelab-iac` repository is the **single source of truth** for every node, service, DNS record, and reverse-proxy route in the homelab. Rather than hand-editing configs on individual machines, all state is declared in Ansible inventories, playbooks, and helper scripts, then committed to Git before execution. This enforces reproducible, auditable infrastructure.

The architecture is an **asymmetric 3-tier AI pipeline** orchestrated from a dedicated control plane:

- **Control Plane (`ai-master`):** Runs only lightweight Python/FastAPI routing (`~/lab-runner/web.py` on `:8090`), tool registries, and state management. Never hosts heavy model weights or vector databases.
- **Tier-0 Sensory & Memory Hub (`orin-nano`):** Handles STT (`:8001`), TTS (`:8880`), and RAG vector search (`:8002` / Qdrant `:6333`).
- **Tier-1 Fast Tactician (`z170n`):** Executes rapid coding and tool-calling loops on discrete GPU VRAM (`Qwen2.5-Coder-14B` on `:8080`).
- **Tier-2 Deep Strategist (`agx-orin`):** Handles complex multi-file reasoning and architecture diagnostics (`Qwen2.5-32B` on `:8080`).
- **Edge & Gateway (`pihole`):** DNS, DHCP, PXE/TFTP, Caddy reverse proxy, and Tailscale HTTPS gateway.

All nodes sit on a **flat Layer 2 subnet** (`192.168.1.0/24`) with static DHCP reservations. The Goalake 9-port switch (8× 2.5GbE + 1× 10GbE SFP+) connects everything, and its VLAN toggle must remain **OFF** (`DIR-004`) so all cluster nodes communicate freely.

---

## 2. Configuration & Components

### Inventory & Node Registry

The inventory is organized into Ansible groups that map directly to node roles. Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` (`DIR-006`).

| Node / Role | Hostname (`IP`) | Key Responsibilities |
|:--|:--|:--|
| Control Plane | `ai-master` | Raphael web runner, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | STT, TTS, Qdrant, FastEmbed, NFS |
| Tier-1 Fast Tactician | `z170n` | `llama-server` 14B coder model |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` 32B, vision offload |
| Edge / DNS / PXE | `pihole` | Pi-hole, Caddy, Tailscale, TFTP |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, `cloudflared` |

> **Note:** Rescued hardware may be swapped at any time (`DIR-008`). Always resolve live addresses from `inventory.json` rather than hardcoding IPs.

### DNS & Network Truth

`inventory.ini`, `scripts/render_network_truth.py`, and `playbooks/sync-network-truth.yml` are the **sole owners** of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks. To add a subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy Reverse Proxy

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside the playbook so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale Invariants

`pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Windows clients must have no stale persistent routes (`route print 192.168.1.*`). The `cluster_health.py` tool monitors Tailscale health and sends push alerts if the subnet route drops.

---

## 3. Deployment & Wiring

### Playbook Ownership Map

| Playbook | Target | Manages |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, autossh, Docker |
| `sync-network-truth.yml` | `pihole` | DNS hosts, DHCP, `/etc/hosts` |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, Docker Compose |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route blocks only |

### Key Ports & Services

| Service | Host | Port |
|:--|:--|:--|
| Raphael Web UI | `ai-master` | `8090` |
| STT (faster-whisper) | `orin-nano` | `8001` |
| TTS (Kokoro-82M) | `orin-nano` | `8880` |
| RAG API | `orin-nano` | `8002` |
| Qdrant Vector DB | `orin-nano` | `6333` |
| LLM Inference | `z170n` / `agx-orin` | `8080` |
| Pi-hole Web UI | `pihole` | `8080` / `8443` |
| Caddy Reverse Proxy | `pihole` | `80` / `443` |

### Systemd & Init Systems

Most nodes use **systemd**. The `appliance-pi` runs **Alpine Linux with OpenRC** (no `systemd`, busybox userland) — use `community.general.apk` for packages and `ansible.builtin.service` for service management. Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against `sandbox-pi`.

### PXE/TFTP Boot

Pi-hole's dnsmasq drop-in (`02-pxe.conf`) enables TFTP from `/opt/infra/pxe` and serves `netboot.xyz.kpxe` (BIOS) and `netboot.xyz.efi` (UEFI x86_64) to non-Raspberry-Pi clients. Raspberry Pi MAC prefixes are tagged separately for custom boot handling.

### Remote Access

External clients connect via **Cloudflare Tunnel + Cloudflare Access** with Service Tokens over HTTPS (TCP 443). Local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy without traversing the internet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure as Code — declaring all server configs in version-controlled files instead of manual edits |
| **DNS** | Domain Name System — translates human-readable names (e.g., `wiki.home`) to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:38 AM EST.*
