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

Three strict ownership rules govern ingress, [DNS](/glossary#dns), and [Caddy](/glossary#caddy) configuration:

1. **DNS & DHCP**: `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook.
2. **Caddy**: `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED` markers so `deploy-ee-kanban.yml` remains idempotent.
3. **Networking**: Keep Caddy on `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.

### EE-Kanban Dual-Instance Architecture

| Plane | Host & Port | Workspace |
|---|---|---|
| Prod | `infra-pi-01.home` (`:8088`) | `/mnt/telemetry-data/kanban` |
| Dev | `infra-pi-01.home` (`:8089`) | `/mnt/telemetry-data/kanban-dev` |

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Scout & Surgeon Pipeline Stages

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/contract tarball |
| Scout | `z170n` (`192.168.1.103`) | Identify target slices |
| Surgeon | `agx-orin` (`192.168.1.128`) | Generate edits |
| Verify | `ai-master` → `orin-nano` | Syntax check & diff |

## Deployment & Wiring

### Service Bringup SOP

1. **Select Node** from inventory based on service requirements (CPU, RAM, [GPU](/glossary#gpu)).
2. **Prepare Directory**: create `/opt/<service>` on the target node.
3. **Deploy**: run `ansible-playbook -i inventory.ini playbooks/<service>.yml`.
4. **Start & Enable**: use `systemd` or `OpenRC` as appropriate.
5. **Verify**: health check, review logs, rollback if needed.
6. **Post-Deploy**: commit to `homelab-iac`, update wiki, run `wiki_manage` with `action="reindex"`.

### EE-Kanban Deployment Commands

- **Prod**: `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev**: `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **PR Branch to Dev**: `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>`

### Key Lessons & Gotchas

- **Diskless Alpine OpenRC**: `HOME` is unset for background daemons. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git` dirs**: fails on read-only `.git/objects/*` (`0444`). Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: the remote command string matches its own process. Filter with `int(p) != os.getpid()` and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: triggers Jinja2 template errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: `pihole-FTL --config` prints unquoted bracketed items. Strip brackets, split on `,`, and write back as a JSON array.

### OtterWiki Migration

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`.
4. Verify with `--check --diff`, then apply. Confirm `http://wiki.home` loads correctly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CICD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **DNS** | Domain Name System — translates domain names (e.g., `kanban.home`) to IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`). |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure. |
| **SOP** | Standard Operating Procedure — a documented, repeatable set of steps for a routine operation. |
| **SSH** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:45 PM EST.*
