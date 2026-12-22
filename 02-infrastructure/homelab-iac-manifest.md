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
| Sensory & RAG Hub | `orin-nano` | STT `:8001`, TTS `:8880`, Qdrant `:6333` |
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (14B) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080` (32B) |
| Edge / DNS / PXE | `pihole` (`192.168.1.2`) | Pi-hole, Caddy, Tailscale |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | ARM64 `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, `cloudflared` |

### Ingress Guardrails (`ingress-guardrails.md`)

Strict ownership rules prevent configuration drift:

- **DNS & DHCP:** `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml`.
- **Caddy:** `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers for idempotent Kanban route injection.
- **Tailscale:** Caddy must use `network_mode: host`; `pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes`.

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` runs concurrent health checks (8-thread pool) across all nodes from `inventory.json`. It sends a Pushover alert if `pihole`'s Tailscale subnet route drops or `tailscaled` becomes unhealthy.

---

## 3. Deployment & Wiring

### Pi-hole Playbook (`playbooks/pihole.yml`)

Targets `hosts: pihole` with `become: true`. Key responsibilities:

| Task Area | Detail |
|:--|:--|
| Packages | `autossh`, `docker.io`, `docker-compose`, `tailscale` |
| Pi-hole v6 config | Enable `/etc/dnsmasq.d` loading, set upstreams (`1.1.1.1`, `1.0.0.1`) |
| dnsmasq drop-ins | `02-pxe.conf` (PXE/TFTP boot), `05-raphael-dns.conf` (DNS pin) |
| Directory structure | `/opt/infra`, `/opt/infra/caddy`, `/opt/infra/caddy/data` |
| Autossh tunnels | `raphael-tunnel` → `ai-master:8090` |

**PXE/TFTP** is configured via `02-pxe.conf`: BIOS and EFI x86_64 clients boot `netboot.xyz` from `pihole`; Raspberry Pi MAC prefixes are excluded and get a dedicated boot prompt.

### DNS Host Entries

`pihole.yml` declares `pihole_hosts` mapping all internal FQDNs to `192.168.1.2` (Caddy): `raphael.home`, `wiki.home`, `jellyfin.home`, `immich.home`, `kanban.home`, `telemetry.maynard-homelab.dev`, and their `.maynard-homelab.dev` counterparts.

### Remote Access

- **External:** Cloudflare Tunnel + Cloudflare Access (HTTPS TCP 443 via `cloudflared`).
- **Internal LAN:** Split-DNS on `pihole` resolves domains directly to `caddy`—no internet traversal.
- **Tailscale:** Subnet routing (`192.168.1.0/24`) from `pihole` gives mobile devices LAN access.

### Sandbox & Appliance Pitfalls

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh`, never `local`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`). Use `community.general.apk` and `ansible.builtin.service` modules.

### Post-Deploy Verification

After Caddyfile edits: `docker restart caddy`, then confirm `docker ps` shows `Up` (not `Restarting`) and `HTTP/2 200` on the target domain.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure as Code—declaring server configs in version-controlled files instead of manual edits. |
| **DNS** | Domain Name System—translates human-readable names (e.g., `wiki.home`) to IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **PXE** | Preboot Execution Environment—boots a machine over the network instead of from local disk. |
| **TFTP** | Trivial File Transfer Protocol—simple protocol used by PXE to download boot files. |
| **ST

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:37 AM EST.*
