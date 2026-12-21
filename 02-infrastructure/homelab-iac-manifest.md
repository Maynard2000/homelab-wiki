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
| `[sensory]` | `orin-nano` | STT (`:8001`), TTS (`:8880`), RAG/Qdrant (`:8002`/`:6333`) |
| `[tier1]` | `z170n` | `llama-server` 14B Coder (`:8080`), fast tool loops |
| `[tier2]` | `agx-orin` | `llama-server` 32B Strategist (`:8080`), vision (`:8082`) |
| `[edge]` | `pihole` (`192.168.1.2`) | Pi-hole DNS/DHCP, Caddy proxy, Tailscale gateway |
| `[sandbox]` | `sandbox-pi` (`192.168.1.99`) | ARM64 staging, `--check --diff` dry runs |
| `[appliance]` | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, standalone dev node |

### DNS & Reverse-Proxy Ownership

[DNS](/glossary#dns) and [DHCP](/glossary#dhcp) records are **not** managed by service playbooks. The sole owners are:

1. `inventory.ini` + `scripts/render_network_truth.py`
2. `playbooks/sync-network-truth.yml`

To add a subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

Caddy configuration lives exclusively under `deploy-cloudflare-https.yml`, which owns `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Never duplicate Caddyfile tasks into `playbooks/pihole.yml`.

### Key Service Ports

| Service | Port | Node |
|:--|:--|:--|
| Raphael Web UI | `:8090` | `ai-master` |
| STT (faster-whisper) | `:8001` | `orin-nano` |
| TTS (Kokoro-82M) | `:8880` | `orin-nano` |
| RAG / Qdrant | `:8002` / `:6333` | `orin-nano` |
| LLM Inference | `:8080` | `z170n`, `agx-orin` |
| Vision (on-demand) | `:8082` | `agx-orin` |
| Pi-hole Web UI | `:8080`/`:8443` | `pihole` |

---

## 3. Deployment & Wiring

### Playbook Structure

The `pihole.yml` playbook handles Pi-hole v6 configuration, dnsmasq drop-ins (PXE boot, Raphael DNS), Docker/Caddy deployment, autossh tunnels, and Tailscale setup. It installs `autossh`, `docker.io`, `docker-compose`, and `tailscale` as prerequisites.

Key deployment patterns:

- **dnsmasq drop-ins** are deployed to `/etc/dnsmasq.d/` with `0644` permissions and trigger a `pihole-FTL` restart via handler.
- **PXE/TFTP** is enabled via `02-pxe.conf`, serving `netboot.xyz.kpxe` and `.efi` images from `/opt/infra/pxe` with Raspberry Pi MAC-based boot detection.
- **Autossh tunnels** forward `ai-master:8090` through `pihole` for remote access.

### Tailscale & Remote Access

`pihole` must advertise the `192.168.1.0/24` subnet route:

```bash
tailscale set --advertise-routes=192.168.1.0/24
```

Caddy runs in `network_mode: host` to avoid Docker `userland-proxy` stalls with Tailscale subnet routing. External access uses **Cloudflare Tunnel + Cloudflare Access** with Service Tokens over HTTPS (TCP 443).

### Health Monitoring

The `cluster_health.py` tool runs concurrent health checks across all inventory nodes using a thread pool (8 workers). It reads `inventory.json` for node addresses and sends push notifications if `pihole`'s Tailscale subnet route drops.

### Sandbox & Appliance Caveats

- **`sandbox-pi` (`192.168.1.99`):** ARM64 — always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh`, never `local`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` for packages and `ansible.builtin.service` for service management.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files instead of manual edits |
| **DNS** | Domain Name System — translates human-readable names (like `raphael.home`) to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **PXE** | Preboot Execution Environment — boots a machine over the network instead of from a local disk |
| **TFTP** | Trivial File Transfer Protocol — simple protocol used by PXE to download boot files |
| **VLAN** | Virtual Local Area Network — logically segments a network; kept OFF here so all nodes see each other |
| **SFP+** | Small Form-factor Pluggable Plus — a

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:19 PM EST.*
