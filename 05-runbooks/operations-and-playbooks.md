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

**Verified working pattern:** Always run `ansible -i <inventory> <group> -m ping` before executing any new or staging playbook.

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is deployed to all edge nodes via `ssh-copy-id`. Passwordless `sudo` and Docker access are active on sandbox and appliance nodes.

### Node Profiles

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | DNS + `apkovl` persistence |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, avoid port `8080` (occupied by a `python3` service). Use `8088` for staging.
- On Alpine (`appliance-pi`), use `community.general.apk` and `ansible.builtin.service` (OpenRC, no `systemd`).
- Verify open ports with `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint checks should use `delegate_to: localhost` from `ai-master` to verify LAN reachability.

### `profile_infra.yaml`

This file declares roles and intended services per node. The `_wiki_planner.py` tool reads it to generate per-node wiki pages. It must remain free of mutable hardware facts — treat it as a logical intent manifest, not a hardware inventory.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod (`:8088`) on `infra-pi-01` |
| `-e target_env=dev` | Dev (`:8089`) on `infra-pi-01` |
| `-e target_env=dev -e git_branch=fix/<branch>` | Specific PR branch to Dev |

**Prod plane** runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. **Dev plane** runs `ee-kanban-dev` + `ee-kanban-dev-worker` with workspace `/mnt/telemetry-data/kanban-dev`. Both planes are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, syncs to Dev (`:8089`), replays the frozen snapshot, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Diskless Alpine SSH & Daemon Patterns

OpenRC background processes on diskless Alpine fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`.

### File Transfer & Process Management

- **Copying git-initialized directories:** Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead of `scp -r` to avoid read-only `.git/objects` permission errors.
- **Killing background processes:** `pkill -f` over SSH can self-terminate the shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`.
- **Caddy `{uri}` in Ansible:** Inline `-a` strings containing `{uri}` trigger Jinja2 errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### Known Hosts & IP Changes

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **PR** | Pull Request — a proposed code change submitted for review before merging |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred |
| **TLA** | Three-Letter Acronym — any abbreviation formed from initial letters of a phrase |
| **YAML** | Yet Another Markup

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:45 PM EST.*
