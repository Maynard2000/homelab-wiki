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

SSH keys use the dedicated homelab identity at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node Profiles

| Node | OS / Role |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC, no systemd |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | DNS + apkovl persistence |

### Platform-Specific Modules

- **Alpine nodes** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` is available.
- **ARM64 nodes** (`sandbox-pi`): Always verify container images support `linux/arm64` before deploying.
- **Docker tasks**: Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which does not exist). Port mappings follow `HOST:CONTAINER` syntax.

### EE-Kanban Dual-Instance Architecture

The `deploy-ee-kanban.yml` playbook manages two parallel planes on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

Ingress routes `kanban.home` → `https://maynard-homelab.dev` for prod, and `kanban-dev.home` for dev (with an amber DEV banner). OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `ai-master`:

```bash
# Deploy EE-Kanban production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy EE-Kanban dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
2. **Port availability**: Run `ss -tulpn` on the target to confirm the desired port is free. Port `8080` is occupied on `sandbox-pi` by a `python3` service — use `8088` or higher.
3. **Inventory integrity**: Verify no stale `host_vars` files override `ansible_connection` to `local`.

### Known Port Assignments

| Host | Port | Service |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | `8088` | Nginx container staging |
| `infra-pi-01.home` | `8088` | EE-Kanban prod |
| `infra-pi-01.home` | `8089` | EE-Kanban dev |
| `sandbox.home` | `8095` | SSH prototype staging |

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. Patched code syncs to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped sudoers, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. A PR opens on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys `target_env=prod`.

### SSH & Key Management

- Deploy keys for diskless Alpine nodes are stored on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) with explicit `-o StrictHostKeyChecking=no` flags for OpenRC daemons.
- When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### File Transfer Gotchas

- **Never use `scp -r`** for git-initialized directories — `.git/objects/*` files are read-only (`0444`) and will cause failures on subsequent deploys. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:22 AM EST.*
