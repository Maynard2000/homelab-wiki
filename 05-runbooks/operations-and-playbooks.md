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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/` override file once silently forced playbooks to execute on `ai-master` instead of the intended target.

**Key inventory rules:**

- Always verify `ansible_connection` is `ssh` before running playbooks.
- SSH key: `/home/maynard/.ssh/id_ed25519_homelab` deployed via `ssh-copy-id`.
- Pre-flight check: `ansible -i <inventory> <group> -m ping` before any new playbook.
- If a host key changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes`, and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless; `apkovl` persistence |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses `8088:80` instead. Always run `ss -tulpn` before assigning new ports. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost`.

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Services |
|---|---|---|
| Prod | `8088` | `ee-kanban` + `ee-kanban-worker` |
| Dev | `8089` | `ee-kanban-dev` + `ee-kanban-dev-worker` |

Deployment commands from `~/homelab-iac`:

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Self-Healing PR Pipeline

The automated RCA (Root Cause Analysis) loop operates as follows:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Diskless Alpine Gotchas

On diskless Alpine nodes, OpenRC background processes fail with `exit status 255` because `HOME` is unset or `/.ssh/known_hosts` is not writable. The fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

When copying git-initialized project directories, `scp -r` fails on subsequent deploys due to read-only `.git/objects/*` files (`0444`). Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.

### Caddy & Pi-hole Integration

Passing Caddy `{uri}` inside Ansible `-m shell -a` strings triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead. Pi-hole v6 `dns.hosts` format requires stripping brackets and splitting on commas before JSON parsing — keep `playbooks/pihole.yml` as the source of truth.

### Manual Project Porting (Prod → Dev)

```bash
ssh maynard@infra-pi-01.home \
  "python3 /mnt/telemetry-data/kanban-dev/import_project_from_prod.py <PROJECT_ID>"
```

### Headless Daemon Prerequisite

Before automated pipelines function, save LLM settings in **⚙️ Settings** at least once so `/mnt/telemetry-data/kanban/config.json` exists on disk. Toggle **🤖 Daemon: ON** in the top bar to set `runner_active: true` in `.board_state.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:41 AM EST.*
