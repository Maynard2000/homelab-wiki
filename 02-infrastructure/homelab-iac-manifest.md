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
| Sensory & RAG Hub | `orin-nano` | STT `:8001`, TTS `:8880`, RAG `:8002`, Qdrant `:6333` |
| Tier-1 Fast Tactician | `z170n` | `llama-server` `:8080` (14B Coder) |
| Tier-2 Deep Strategist | `agx-orin` | `llama-server` `:8080` (32B), Vision `:8082` |
| Edge / DNS / Gateway | `pihole` | Pi-hole FTL, Caddy, Tailscale, PXE/TFTP |
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` dry runs |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC, `cloudflared` |

### DNS & Reverse-Proxy Ownership

DNS and DHCP records are owned **exclusively** by `inventory.ini`, `scripts/render_network_truth.py`, and `playbooks/sync-network-truth.yml`. Never add `pihole-FTL --config dns.hosts` tasks to service playbooks. To add a subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

Caddy configuration lives at `pihole:/opt/infra/caddy/Caddyfile` and is owned solely by `deploy-cloudflare-https.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` stays idempotent.

### Tailscale & Ingress

Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. The `pihole` node must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. External clients connect through **Cloudflare Tunnel + Cloudflare Access**; local LAN clients resolve internal domains via split-DNS on `pihole` directly to Caddy.

### Cluster Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` runs concurrent health checks across all nodes (8-thread pool). It reads `inventory.json` for node addresses and sends a Pushover alert if `pihole`'s Tailscale subnet route drops or `tailscaled` becomes unhealthy.

---

## 3. Deployment & Wiring

### Playbook Ownership Map

| Playbook | Target | Manages |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole FTL, dnsmasq drop-ins, autossh tunnels, Docker |
| `sync-network-truth.yml` | `pihole` | DNS hosts, DHCP hosts, `/etc/hosts` |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile, docker-compose, Caddy container |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route blocks (idempotent) |

### Pi-hole Service Configuration

The `pihole.yml` playbook installs `autossh`, `docker.io`, `docker-compose`, and `tailscale`. It enables Pi-hole v6's `/etc/dnsmasq.d` loading, configures upstream DNS (`1.1.1.1`, `1.0.0.1`), and deploys custom dnsmasq drop-ins including PXE/TFTP boot support (`02-pxe.conf`) and Raphael DNS routing (`05-raphael-dns.conf`). An `autossh` tunnel forwards port `8090` from `pihole` to `ai-master` for external Raphael access.

### Sandbox & Appliance Constraints

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh` (never `local`) before running playbooks.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management.

### Post-Deploy Verification

After Caddyfile edits, always run `docker restart caddy` and verify `docker ps` shows `Up` (not `Restarting`) plus `HTTP/2 200` on the target domain. Check `route print 192.168.1.*` on Windows to confirm no stale persistent routes exist.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:--|:--|
| **IaC** | Infrastructure-as-Code—declaring all infrastructure in version-controlled files rather than manual setup |
| **DNS** | Domain Name System—translates human-readable hostnames to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network |
| **PXE** | Preboot Execution Environment—boots a machine over the network instead of from local disk |
| **TFTP** | Trivial File Transfer Protocol—simple protocol used to serve boot files during PXE |
| **STT** | Speech-to-Text—converts spoken audio into written text |
| **TTS** | Text-to

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:15 AM EST.*
