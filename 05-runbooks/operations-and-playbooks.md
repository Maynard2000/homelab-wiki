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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to silently execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | Use `community.general.apk`, no `systemd` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless; persist via `apkovl` overlay |

### Docker Module Gotcha

Always use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist. Docker port mappings follow `HOST:CONTAINER` syntax. On `sandbox-pi`, port `8080` is occupied by an existing `python3` service; use `8088` or higher for sandbox staging.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment runs two planes on `infra-pi-01.home`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + `ee-kanban-worker` |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + `ee-kanban-dev-worker` |

**Deploy commands** (from `~/homelab-iac`):

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness`. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge**: Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Diskless Alpine OpenRC Daemon Pattern

On diskless Alpine nodes, `HOME` is unset and `/.ssh/known_hosts` is not writable, causing background SSH processes to fail with exit status `255`. The fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking=no` flags.

### File Transfer Over SSH

Copying git-initialized directories via `scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Use tar streaming instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Pre-Flight Checks

Before running any new playbook against a staging node:

```bash
ansible -i inventory.ini <group> -m ping
```

Verify port availability with `ss -tulpn` on the target. Delegate HTTP endpoint checks to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

### Manual Project Porting (Prod → Dev)

```bash
ssh maynard@infra-pi-01.home "python3 /mnt/telemetry-data/kanban-dev/import_project_from_prod.py <PROJECT_ID>"
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **RCA** | Root Cause Analysis — systematic investigation of a failure to identify its origin |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLA** | Three-Letter Acronym — abbreviation formed from initial letters of each word |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **`apkovl`** | Alpine Package Overlay — a tarball persisting filesystem changes on diskless Alpine installs |
| **Hub-and-spoke** | Network topology where one central node (hub) manages all peripheral nodes (spokes) |
| **Flux-Resil

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:20 PM EST.*
