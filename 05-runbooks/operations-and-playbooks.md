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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Quirks |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no systemd |
| `infra-pi-01.home` (`:8088`) | Diskless Alpine; OpenRC daemons |
| `ai-master` (`192.168.1.102`) | Control node; Ansible + lab-runner |

For Alpine targets, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. For Docker containers, use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| SSH Prototype Staging | `sandbox.home` | `8095` |

Port `8080` on `sandbox-pi` is reserved (occupied by a `python3` service). Always run `ss -tulpn` before assigning sandbox ports.

## Deployment & Wiring

### EE-Kanban CI/CD

The dual-instance deployment uses branch-based environment targeting:

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

**Prod Plane** (`infra-pi-01.home:8088`): OpenRC services `ee-kanban` + `ee-kanban-worker`, workspace `/mnt/telemetry-data/kanban`, ingress via `kanban.home` / `kanban.maynard-homelab.dev`.

**Dev Plane** (`infra-pi-01.home:8089`): OpenRC services `ee-kanban-dev` + `ee-kanban-dev-worker`, workspace `/mnt/telemetry-data/kanban-dev`, ingress via `kanban-dev.home` with amber DEV banner.

Persistence is achieved by committing OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`.

### Self-Healing PR Pipeline

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness`. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge**: Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Diskless Alpine Gotchas

- **`HOME` unset in OpenRC**: Store deploy keys on persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` over read-only `.git/objects`**: Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Use `ansible -m script` or `blockinfile` instead of inline shell strings containing `{uri}`.

### Pre-Flight Checklist

Before running any new playbook against a target:

1. Verify `ansible_connection` is `ssh` (not `local`) in both `hosts.yml` and any `host_vars` overrides.
2. Ping the target: `ansible -i inventory.ini <group> -m ping`.
3. Confirm no stale `host_vars` files override connection settings.
4. For Docker deployments, check `ss -tulpn` for port conflicts.
5. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:30 AM EST.*
