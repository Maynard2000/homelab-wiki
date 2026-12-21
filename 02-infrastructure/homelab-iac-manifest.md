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
| `[control]` | `ai-master` (`192.168.1.20`) | Control plane, Ansible controller |
| `[infra]` | `pihole` (`192.168.1.2`) | DNS, DHCP, Caddy, PXE |
| `[tier0]` | `orin-nano` | STT, TTS, RAG, Qdrant, NFS |
| `[tier1]` | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference |
| `[tier2]` | `agx-orin` | Deep reasoning, vision/ML |
| `[sandbox]` | `sandbox` (`192.168.1.99`) | `--check --diff` staging |
| `[workers]` | `appliance` (`192.168.1.167`) | PXE-booted Alpine worker |

### Key Service Ports

| Hostname (`IP`) | Service | Port |
|:--|:--|:--|
| `ai-master` | Raphael web runner (FastAPI) | `:8090` |
| `orin-nano` | STT (`faster-whisper`) | `:8001` |
| `orin-nano` | TTS (`Kokoro-82M`) | `:8880` |
| `orin-nano` | RAG / Qdrant | `:8002` / `:6333` |
| `z170n` | `llama-server` (14B Coder) | `:8080` |
| `agx-orin` | `llama-server` (32B) | `:8080` |
| `agx-orin` | Vision (`Qwen2.5-VL-7B`) | `:8082` |
| `pihole` | Pi-hole web UI | `:8080` / `:8443` |

### DNS & Ingress Ownership Rules

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. **Never** add DNS host tasks to `playbooks/pihole.yml` or any service playbook. To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy Reverse Proxy Ownership

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` remains idempotent. Always trigger `docker restart caddy` after edits and verify `docker ps` shows `Up` with `HTTP/2 200`.

### Tailscale & Network Invariants

- Caddy runs on `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- `pihole` must advertise `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- Windows must have no stale persistent routes (`route print 192.168.1.*`).

### Sandbox & Appliance Pitfalls

- **`sandbox-pi` (`192.168.1.99`):** ARM64. Always verify container images support `linux/arm64`. Ensure `ansible_connection` is SSH (never `local`).
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.

---

## 3. Deployment & Wiring

### Playbook Execution Order

| Playbook | Target | Purpose |
|:--|:--|:--|
| `sync-network-truth.yml` | `pihole` | DNS/DHCP/hosts sync |
| `pihole.yml` | `pihole` | Pi-hole, dnsmasq, PXE |
| `deploy-cloudflare-https.yml` | `pihole` | Caddy + Cloudflare |
| `deploy-ee-kanban.yml` | `pihole` | Kanban route injection |

### PXE & DHCP Configuration

`pihole.yml` deploys dnsmasq drop-in files to `/etc/dnsmasq.d/`:

- **`02-pxe.conf`:** Enables TFTP (`tftp-root=/opt/infra/pxe`), matches BIOS/EFI client architectures, and serves `netboot.xyz.kpxe` / `netboot.xyz.efi` for non-Raspberry-Pi nodes.
- **`05-raphael-dns.conf`:** Resolves `raphael.home` to `pihole`'s IP.

Pi-hole v6 requires `misc.etc_dnsmasq_d true` to load `/etc/dnsmasq.d` drop-ins. Upstream DNS is set to `1.1.1.1` and `1.0.0.1`.

### SSH Tunnels

`autossh` tunnels are configured on `pihole` to forward services from internal nodes. The `raphael-tunnel` forwards port `8090` to `ai-master`'s web runner.

### Cluster Health Monitoring

`lab-runner/tools/cluster_health.py` runs concurrent health checks (8 threads) across all nodes from `inventory.json`. It monitors Tailscale health on `pihole` and sends push notifications if the subnet route `192.168.1.0/24` drops or `tailscaled` becomes unhealthy.

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:38 AM EST.*
