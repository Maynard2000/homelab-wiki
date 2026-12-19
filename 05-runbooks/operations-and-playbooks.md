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

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster. It maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced playbooks to execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Inventory

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `orin-nano` | AST contract mapping |
| `z170n` | Scout target slices |
| `agx-orin` | Draft verified edits |

### Module & Platform Gotchas

- **Alpine Linux** (`appliance-pi`): uses `apk` + OpenRC, no `systemd`, busybox userland. Use `community.general.apk` and `ansible.builtin.service`.
- **Docker modules**: always use `community.docker.docker_container` — `ansible.builtin.docker_container` is invalid.
- **Port mappings**: Docker port syntax is `HOST:CONTAINER`. On `sandbox-pi`, avoid port `8080` (occupied by a `python3` service); use `8088` instead.
- **Caddy `{uri}` in Ansible**: passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### EE-Kanban Dual-Instance Architecture

The EE-Kanban deployment runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

Ingress routes `kanban.home` → `https://maynard-homelab.dev` and `kanban-dev.home` → dev plane (amber DEV banner). OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `~/homelab-iac`:

```bash
# Deploy EE-Kanban production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy EE-Kanban dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Verification

Before running any new staging playbook, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Check open ports on target nodes with `ss -tulpn` before assigning new service ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` in playbooks.

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated self-healing loop:

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the issue. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge**: Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, and deploy `target_env=prod`.

### Diskless Alpine Daemon Patterns

When running background services on diskless Alpine nodes, `HOME` may be unset and `/.ssh/known_hosts` unwritable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options. For file copying, stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` conflicts.

### Pi-hole DNS Configuration

Pi-hole v6 `dns.hosts` format prints unquoted bracketed items that break `json.loads()`. Strip `[` / `]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` updated as the source of truth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:10 AM EST.*
