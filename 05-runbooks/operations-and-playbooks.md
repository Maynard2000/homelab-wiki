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

Three strict ownership rules govern ingress, [DNS](/glossary#dns), and Caddy:

1. **DNS & DHCP**: `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.
2. **Caddy**: `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` remains idempotent.
3. **Networking**: Keep Caddy on `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.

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

A self-healing PR pipeline triggers on `3/3 ESCALATED` tasks: `worker.py` classifies the bug, `rca_ops.run_harness_pr_pipeline()` patches and tests on a `fix/<rca-id>` branch, replays against the live Dev instance, and opens a GitHub PR for human merge.

### Scout & Surgeon Pipeline

The 5-stage workflow spans four nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/contract tarball |
| Scout | `z170n` (`192.168.1.103`) | Target slice ID |
| Surgeon | `agx-orin` (`192.168.1.128`) | Edit generation |
| Verify | `ai-master` → `orin-nano` | Sandbox + diff |

Verified patches are written to `~/lab-runner/.pending_tools/` and require explicit **Approve & Apply Patch** in the web UI before touching live files.

## Deployment & Wiring

### Service Bringup SOP

1. **Select node** from inventory based on resource requirements.
2. **Prepare directory** on target (e.g., `/opt/<service>`).
3. **Deploy** via `ansible-playbook -i inventory.ini playbooks/<service>.yml`.
4. **Start & enable** using `systemd` or `OpenRC` as appropriate.
5. **Verify** health checks and logs; rollback if needed.
6. **Post-deploy**: commit to `homelab-iac`, update wiki, reindex Qdrant RAG.

### Common Deployment Gotchas

- **Diskless Alpine OpenRC**: Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking` since `HOME` is unset in background daemons.
- **`scp -r` on `.git/` dirs**: Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` failures.
- **`pkill -f` self-termination**: Pass a Python snippet via `stdin` that filters `os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Use `ansible -m script` or `blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Strip brackets, split on `,`, write back as JSON array via `pihole-FTL --config`.

### OtterWiki Migration

```bash
docker-compose -f /opt/otterwiki/docker-compose.yml down
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/
ansible-playbook -i inventory.ini playbooks/otterwiki.yml --check --diff
```

Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml` to the new node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **DNS** | Domain Name System — translates domain names (e.g., `kanban.home`) to IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for repeatable tasks. |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:50 PM EST.*
