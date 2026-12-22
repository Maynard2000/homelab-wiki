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
| CI / Staging Sandbox | `sandbox-pi` (`192.168.1.99`) | `--check --diff` staging |
| Standalone Appliance | `appliance-pi` (`192.168.1.167`) | Alpine Linux, `cloudflared` |

### DNS & Reverse-Proxy Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. To add a subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

**Never** add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.

### Caddy & HTTPS

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs in `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Preserve `# BEGIN/END ANSIBLE MANAGED` markers inside the playbook so `deploy-ee-kanban.yml` remains idempotent.

### Tailscale Invariants

`pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`. Windows clients must have no stale persistent routes (`route print 192.168.1.*`). The `cluster_health.py` tool monitors Tailscale status and sends a push alert if the subnet route drops.

### Sandbox & Appliance Gotchas

- **`sandbox-pi` (`192.168.1.99`):** ARM64—always verify container images support `linux/arm64`. Ensure `ansible_connection` is `ssh` (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.

---

## 3. Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|:--|:--|:--|
| `pihole.yml` | `pihole` | Pi-hole FTL, dnsmasq drop-ins, autossh tunnels, Docker |
| `sync-network-truth.yml` | `pihole` | Render DNS/DHCP/hosts from inventory |
| `deploy-cloudflare-https.yml` | `pihole` | Caddyfile + docker-compose for HTTPS |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection (idempotent) |

### Ports & Services on `pihole`

| Service | Port | Notes |
|:--|:--|:--|
| Pi-hole Web UI | `:80` / `:443` | `dns.listeningMode = ALL` |
| Caddy reverse proxy | `:80` / `:443` | `network_mode: host` |
| PXE/TFTP | `:69` (UDP) | `tftp-root=/opt/infra/pxe` |
| Autossh tunnel | `:8090` | Forwards to `ai-master` Raphael web |

### PXE Boot Configuration

`pihole.yml` deploys `02-pxe.conf` into `/etc/dnsmasq.d/`, enabling TFTP and matching BIOS/EFI client architectures. Raspberry Pi MAC prefixes (`dc:a6:32`, `e4:5f:01`, `d8:3a:dd`, `2c:cf:67`) are tagged `rpi` and excluded from generic netboot. Non-Pi nodes receive `netboot.xyz.kpxe` (BIOS) or `netboot.xyz.efi` (UEFI) from `pihole`.

### Systemd & Service Management

On standard Linux nodes (`ai-master`, `orin-nano`, `z170n`, `agx-orin`), services run as systemd units (`raphael-web`, `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, `llama-server`). On `appliance-pi` (Alpine/OpenRC), use `ansible.builtin.service` with `community.general.apk` for package management—no `systemd` available.

### Health Monitoring

`cluster_health.py` runs concurrent checks (8 workers) across all nodes listed in `inventory.json`. It validates service status and triggers push notifications for critical failures (e.g., Tailscale route loss on `pihole`).

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:29 AM EST.*
