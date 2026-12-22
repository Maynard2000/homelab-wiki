# Ansible Deployment & Operational Runbooks

## Purpose & Architecture

Ansible is the primary configuration management and deployment engine for the homelab cluster. Playbooks live in `~/homelab-iac/playbooks/` and target nodes defined in `~/homelab-iac/inventory.ini`. The architecture follows a hub-and-spoke model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing configurations over SSH to edge nodes running diverse operating systems — from ARM64 Raspberry Pis to Alpine Linux appliances.

The system enforces a **Flux-Resilient Hardware Standard**: mutable hardware state (RAM size, DIMM counts, GPU models, `/dev/sd*` paths, NIC names like `enp9s0`) is never hardcoded in `profile_infra.yaml`, playbooks, or systemd units. The `profile_infra.yaml` file remains declarative for roles and intended services only.

Key playbooks in active use:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Provision AGX Orin node |
| `pihole.yml` | Deploy Pi-hole DNS |
| `sync-network-truth.yml` | Reconcile network state |
| `otterwiki.yml` | Deploy OtterWiki service |
| `deploy-ee-kanban.yml` | Deploy EE-Kanban (prod/dev) |
| `deploy-cloudflare-https.yml` | Own Caddyfile & Docker Compose |

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster. It maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. `ansible_connection` must always be set to `ssh`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### DNS & Ingress Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook. To add a new subdomain or node, update `VHOSTS` in `scripts/render_network_truth.py` or `inventory.ini` and run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Reverse Proxy

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` remains idempotent. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` plus `HTTP/2 200` on the external domain.

### EE-Kanban Dual-Instance

| Plane | Host & Port | Workspace |
|---|---|---|
| Prod (`main`) | `infra-pi-01.home:8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `infra-pi-01.home:8089` | `/mnt/telemetry-data/kanban-dev` |

Deploy commands:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence.

### Networking Invariants

Keep Caddy on `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`, `dns.listeningMode = ALL`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Ensure `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.

## Deployment & Wiring

### Service Bringup SOP

1. **Select Node** from inventory based on service requirements (CPU, RAM, [GPU](/glossary#gpu)).
2. **Prepare Directory** on the target node (e.g., `/opt/<service>`).
3. **Deploy** via the relevant [Ansible](/glossary#ansible) playbook.
4. **Start & Enable** using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
5. **Verify** service status, logs, and health checks.
6. **Post-Deploy Hygiene**: commit to `homelab-iac`, update wiki, reindex Qdrant RAG.

### OtterWiki Migration

```bash
# 1. Stop container on source
docker-compose -f /opt/otterwiki/docker-compose.yml down
# 2. Sync data
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/
# 3. Update hosts in otterwiki.yml and pihole.yml, then verify
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### Scout & Surgeon Pipeline

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Target slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |
| Verify | `ai-master` → `orin-nano` | Syntax & diff check |

Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and require explicit human approval via the web UI before any file is modified.

### Common Gotchas

- **Diskless Alpine `HOME` unset**: OpenRC daemons fail SSH with exit 255. Store deploy keys on the persistent mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items. Strip brackets, split on commas, write back as JSON array.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CICD** | Continuous Integration / Continuous Deployment — automated pipelines that

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:31 PM EST.*
