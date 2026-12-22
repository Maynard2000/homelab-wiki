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

1. **DNS & DHCP**: `inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook. To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run `ansible-playbook playbooks/sync-network-truth.yml`.

2. **Caddy**: `deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Never re-add Caddyfile tasks to `pihole.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` stays idempotent.

3. **Networking**: Keep Caddy on `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`, `dns.listeningMode = ALL`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban system runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace | Ingress |
|---|---|---|---|
| Prod (`main`) | `:8088` | `/mnt/telemetry-data/kanban` | `kanban.home` |
| Dev (`develop`) | `:8089` | `/mnt/telemetry-data/kanban-dev` | `kanban-dev.home` |

Deploy commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Scout & Surgeon Pipeline

The 5-stage [AST](/06-learning/how-rag-works) editing workflow spans four nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/contract tarball |
| Scout | `z170n` (`192.168.1.103`) | Identify target slices |
| Surgeon | `agx-orin` (`192.168.1.128`) | Generate edits |
| Verify | `ai-master` → `orin-nano` | Syntax check & diff |

Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`. Files are only modified after explicit human approval via the web UI.

## Deployment & Wiring

### Service Bringup SOP

1. **Select node** from inventory based on service requirements (CPU, RAM, [GPU](/glossary#gpu)).
2. **Prepare directory** on the target node (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
5. **Verify** service status, logs, and health checks.

Post-deployment: commit to `homelab-iac`, update the wiki, and run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

### OtterWiki Migration

Stop the container on the source (`docker-compose down`), sync data with `rsync -aHAX --numeric-ids`, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff` before applying.

### Common Gotchas

- **Diskless Alpine OpenRC**: `HOME` is unset; store deploy keys on persistent mounts and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own pattern. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 template syntax errors. Use `ansible -m script` or `blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format. Strip brackets, split on commas, and write back as a JSON array.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that configures and deploys software over SSH using YAML playbooks. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used to analyze and edit code programmatically. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:21 AM EST.*
