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

SSH keys are managed per-node. The homelab key pair (`~/.ssh/id_ed25519_homelab`) is installed via `ssh-copy-id` on each target. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01` (`home:8088`) | Alpine/OpenRC | Diskless, `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management — `systemd` is absent. On `sandbox-pi`, Docker modules must use `community.docker.docker_container` (not `ansible.builtin.docker_container`), and port `8080` is reserved by an existing `python3` service.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<br>` | Specific PR to Dev |

Prod and Dev run as separate OpenRC services (`ee-kanban` / `ee-kanban-dev`) with independent workspaces under `/mnt/telemetry-data/`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a remote node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity and correct `ansible_connection` setting.
2. **Port audit**: Run `ss -tulpn` on the target to verify no port conflicts before assigning container or service ports.
3. **Host vars audit**: Check for stale `host_vars/*.yml` files that may override inventory settings.

### Known Port Assignments

| Service | Port | Node |
|---|---|---|
| EE-Kanban Prod | `8088` | `infra-pi-01` |
| EE-Kanban Dev | `8089` | `infra-pi-01` |
| EE-Kanban Staging | `8095` | `sandbox.home` |
| Reserved (conflict) | `8080` | `sandbox-pi` |

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated self-healing loop. When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes the project state, `rca_ops.run_harness_pr_pipeline()` checks out a `fix/<rca-id>` branch, patches the relevant file, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR for human review. Merging to `main` triggers a prod deploy via `target_env=prod`.

### Common Pitfalls & Fixes

- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur when passing `redir https://...{uri}` inline. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **`scp -r` on git-initialized directories**: Read-only `.git/objects/*` files cause exit code `1`/`255`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: The remote command string matches its own pattern. Filter by PID (`int(p) != os.getpid()`) and launch with `subprocess.Popen(..., start_new_session=True)`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back as a proper JSON array.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses SSH to configure and deploy software across remote servers without requiring agents on target nodes. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used by the Scout & Surgeon pipeline to understand and edit source files programmatically. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. |
| **PR** | Pull Request — a request to merge code changes from a branch into the main codebase, typically reviewed before merging. |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure, used here to trigger automated harness fixes. |
| **SSH** | Secure Shell — the cryptographic network protocol used for remote command execution and file transfer between nodes. |
| **`apkovl`** | Alpine Package Overlay — a tarball that persists

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:21 AM EST.*
