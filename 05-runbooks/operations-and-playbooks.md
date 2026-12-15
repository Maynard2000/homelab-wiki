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
| `remove-gpt-sovits.yml` | Tear down GPT-SoVITS |
| `deploy-ee-kanban.yml` | Deploy EE-Kanban (prod/dev) |

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster. It maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced `ansible_connection: local`, causing playbooks to execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Profiles

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01` (`home:8088`) | EE-Kanban prod, diskless Alpine |

### Module Gotchas

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Use `community.general.apk` for Alpine package management.
- Use `ansible.builtin.service` for OpenRC service control on Alpine.
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a two-plane architecture on `infra-pi-01`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main` branch) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop` branch) | `8089` | `/mnt/telemetry-data/kanban-dev` |

Deployment commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`, all committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new or modified node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: Run `ss -tulpn` on the target to verify no port conflicts.
3. **Connection method**: Confirm `ansible_connection: ssh` in both `hosts.yml` and any `host_vars` files.

### Diskless Alpine OpenRC Wiring

Diskless Alpine nodes (like `infra-pi-01`) require special handling for background daemons:

- Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`).
- Pass `-o StrictHostKeyChecking=no` since `HOME` is unset and `/.ssh/known_hosts` is not writable in OpenRC environments.
- Use `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)` to avoid SSH background hangs.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. Patched code syncs to Dev (`:8089`), restarts services via scoped sudoers, loads the frozen snapshot, and verifies the task reaches `Done`.
4. A PR is opened on GitHub via `GITHUB_TOKEN` (`/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys prod.

### Common Pitfalls & Fixes

| Problem | Fix |
|---|---|
| `scp -r` fails on `.git/objects` | Use `tar --exclude=.git` piped via SSH |
| `pkill -f` kills own SSH shell | Filter `int(p) != os.getpid()` in Python snippet |
| Caddy `{uri}` breaks Jinja2 | Use `ansible.builtin.blockinfile` instead of `-a` |
| Pi-hole v6 `dns.hosts` not JSON | Strip brackets, split on comma, rewrite |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code changes. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`). |
| **PR** | Pull Request — a request to merge code changes into the main branch, triggering review and CI. |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure to enable

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:32 AM EST.*
