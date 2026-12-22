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

### Ingress & DNS Guardrails

Three strict ownership rules govern ingress, [DNS](/glossary#dns), and reverse-proxy configuration:

1. **DNS & DHCP** — `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook. To add a subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run `ansible-playbook playbooks/sync-network-truth.yml`.

2. **Caddy** — `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` stays idempotent. Always trigger `docker restart caddy` after edits and verify `docker ps` shows `Up` plus `HTTP/2 200`.

3. **Networking** — Keep Caddy on `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`, `dns.listeningMode = ALL`) so Tailscale subnet clients route directly. Ensure `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `:8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `:8089` | `/mnt/telemetry-data/kanban-dev` |

Deploy commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

A self-healing PR pipeline handles harness bugs: escalated tasks trigger `replay_gate.snapshot_project_for_rca()`, which freezes project state, patches the modular file, runs `pytest -v`, replays on Dev (`:8089`), and opens a GitHub PR for human merge.

### Scout & Surgeon Pipeline

The 3-tier [AST](/06-learning/how-rag-works) editing workflow spans five stages:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/Contract map |
| Scout | `z170n` (`192.168.1.103`) | Target slice ID |
| Surgeon | `agx-orin` (`192.168.1.128`) | Edit generation |

Stage 4 verifies patches in a `/tmp/raphael_surgery_*` sandbox, rejecting any `PYTHON_SYNTAX_ERROR`. Stage 5 requires explicit human approval via the web UI before live files are updated.

## Deployment & Wiring

### Service Bringup SOP

Every new service follows a standard procedure:

1. **Select node** from inventory based on resource requirements.
2. **Prepare directory** on the target (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
5. **Verify** health checks and logs.

Post-deployment hygiene requires a git commit to `homelab-iac`, a wiki update in `home.md`, and a `wiki_manage` reindex for the Qdrant RAG index.

### OtterWiki Migration

Migrating OtterWiki involves: stopping the container (`docker-compose down`), syncing data with `rsync -aHAX --numeric-ids`, updating `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verifying with `--check --diff` before applying.

### Lessons Learned & Gotchas

- **Diskless Alpine OpenRC**: `HOME` is unset for background processes. Store deploy keys on persistent mounts and pass `-o StrictHostKeyChecking` explicitly.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Use `tar --exclude=.git` piped over SSH instead.
- **`pkill -f` self-termination**: The remote command string matches its own process. Filter by PID and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 conflicts. Use `ansible -m script` or `blockinfile` instead of inline shell strings.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format. Strip brackets, split on commas, write back as a JSON array.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:00 PM EST.*
