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

### Ingress & DNS Ownership Guardrails

Three strict ownership rules prevent configuration drift:

1. **DNS & DHCP**: `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `pihole.yml` or any service playbook. To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run `ansible-playbook playbooks/sync-network-truth.yml`.

2. **Caddy**: `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Never re-add Caddyfile tasks to `pihole.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` remains idempotent.

3. **Tailscale**: Keep Caddy on `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.

### EE-Kanban Dual-Instance Architecture

| Plane | Host & Port | Workspace |
|---|---|---|
| Prod | `infra-pi-01.home` (`:8088`) | `/mnt/telemetry-data/kanban` |
| Dev | `infra-pi-01.home` (`:8089`) | `/mnt/telemetry-data/kanban-dev` |

OpenRC services (`ee-kanban`, `ee-kanban-worker`, `ee-kanban-dev`, `ee-kanban-dev-worker`) run on diskless Alpine. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Scout & Surgeon Pipeline Stages

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Target slices |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit hunks |
| Verify | `ai-master` → `orin-nano` | Syntax check |
| Approve | Web UI | Human gate |

## Deployment & Wiring

### Standard Deployment Commands

```bash
# Deploy EE-Kanban Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy EE-Kanban Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Service Bringup SOP

1. **Select node** from inventory based on service requirements (CPU, [RAM](/glossary#ram), [GPU](/glossary#gpu)).
2. **Prepare directory** on the target node (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
5. **Verify** service status, logs, and health check.
6. **Post-deploy**: commit to `homelab-iac`, update wiki, reindex Qdrant RAG.

### OtterWiki Migration Procedure

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads

### Known Gotchas & Fixes

- **Diskless Alpine `HOME` unset**: OpenRC processes fail with exit 255. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` over `.git/objects`**: Read-only `0444` files cause failures. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote command string matches its own process. Filter with `int(p) != os.getpid()` and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Unquoted bracketed output breaks `json.loads()`. Strip brackets, split on comma, write back as JSON array.

### Self-Healing PR Pipeline (EE-Kanban)

Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, replays against Dev (`:8089

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:13 PM EST.*
