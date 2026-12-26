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
| Sensory & RAG Hub | `orin-nano` (`192.168.1.41`) | STT, TTS, Qdrant, RAG |
| Tier-1 Fast Tactician | `z170n` (`192.168.1.40`) | `llama-server` 14B `:8080` |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.42`) | `llama-server` 32B `:8080` |
| Infra / DNS / PXE | `pihole` (`192.168.1.2`) | Pi-hole, Caddy, Tailscale |
| CI / Staging Sandbox | `sandbox` (`192.168.1.22`) | `--check --diff` staging |
| Diskless PXE Workers | `appliance` (`192.168.1.21`) | Disposable Alpine workers |
| Diskless PXE Workers | `worker-01` (`192.168.1.70`) | Disposable PXE workers |

### DNS & Reverse-Proxy Ownership

Pi-hole is the **sole DNS authority**. All local hostnames resolve to `pihole` (`192.168.1.2`), where Caddy reverse-proxies traffic to the correct backend. Managed hostnames include `raphael.home`, `wiki.home`, `jellyfin.home`, `immich.home`, `kanban.home`, and `telemetry.maynard-homelab.dev`.

**Critical guardrail:** Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml`. DNS and DHCP records are owned exclusively by `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml`. To add a subdomain, update `VHOSTS` in `render_network_truth.py` and run the sync playbook.

### Caddy & Tailscale Invariants

Caddy runs on `pihole` with `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`, `dns.listeningMode = ALL`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. The playbook `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside that playbook so `deploy-ee-kanban.yml` remains idempotent.

`pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. The `cluster_health.py` tool monitors Tailscale health and sends push alerts if the subnet route drops.

### PXE & DHCP Boot Configuration

Pi-hole's dnsmasq config (`02-pxe.conf`) handles PXE/TFTP netboot. It matches BIOS (`client-arch 0`) and UEFI x86_64 (`client-arch 7/9`) clients, serves `netboot.xyz.kpxe` / `netboot.xyz.efi` from `/opt/infra/pxe`, and uses MAC-prefix matching (`dc:a6:32:*`, `e4:5f:01:*`, `d8:3a:dd:*`, `2c:cf:67:*`) to identify Raspberry Pi devices and skip generic PXE boot for them.

---

## 3. Deployment & Wiring

### Playbook Ownership Map

| Playbook | Target | Manages |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Packages, DHCP, upstreams, dnsmasq, autossh |
| `sync-network-truth.yml` | `pihole` | DNS hosts, DHCP hosts, `/etc/hosts` |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, docker-compose, tunnels |
| `provision-sandbox-harness.yml` | `sandbox` | Staging environment setup |

### Systemd & Service Management

On `ai-master`, the FastAPI control plane runs as `raphael-web` (systemd service). On `orin-nano`, services include `raphael-router`, `raphael-stt`, `raphael-tts`, and `raphael-rag`. GPU nodes (`z170n`, `agx-orin`) run `llama-server` with `24,576` context and `q8_0` KV cache. The `agx-orin` also exposes a vision model (`Qwen2.5-VL-7B`) on `:8082` via a systemd socket-activated service.

**Exception — `appliance-pi` (`192.168.1.167`):** Runs Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` for packages and `ansible.builtin.service` for service management.

### Sandbox & Staging

`sandbox-pi` (`192.168.1.99`) is an ARM64 Raspberry Pi used for Ansible `--check --diff` dry runs. Always verify `ansible_connection` is set to `ssh` (never `local`) before running playbooks against it. Container images must support `linux/arm64`.

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` reads `inventory.json`,

---
*Curated by Raphael from Git + RAG on 2026-12-25 08:37 PM EST.*
