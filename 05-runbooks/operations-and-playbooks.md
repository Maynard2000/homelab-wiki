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

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, LLM host |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, EE-Kanban |
| `pihole.home` | DNS | Pi-hole v6, apkovl |

### Platform-Specific Modules

Different operating systems require different Ansible modules:

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` is available.
- **ARM64 Raspberry Pi** (`sandbox-pi`): Always verify container images support `linux/arm64`. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which is invalid).
- **Docker port mappings**: Must follow `HOST:CONTAINER` syntax. Check `ss -tulpn` before assigning ports — `8080` is reserved on `sandbox-pi`.

### EE-Kanban Dual-Instance CI/CD

The `deploy-ee-kanban.yml` playbook supports environment-targeted deployments:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` + `ee-kanban-worker` and `ee-kanban-dev` + `ee-kanban-dev-worker`) on `infra-pi-01.home`, backed by persistent storage at `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev`. OpenRC scripts and sudoers entries are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for diskless persistence.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a remote node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: `ss -tulpn` on the target — avoids port collisions.
3. **`host_vars` audit**: Check for stale override files that may set `ansible_connection: local`.

### Common Deployment Patterns

**Container deployment** (sandbox staging): Use `community.docker.docker_container` with explicit `HOST:CONTAINER` port mappings. Delegate HTTP verification to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

**File streaming** (avoiding `.git` permission errors): Stream project files via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead of `scp -r`, which fails on read-only `.git/objects/*` files.

**Caddy configuration**: Never pass `{uri}` inside `ansible -m shell -a` strings — Jinja2 template syntax errors will occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

**Pi-hole DNS entries**: Pi-hole v6 `dns.hosts` output uses unquoted bracketed format. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated RCA (Root Cause Analysis) loop:

1. Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the failure.
2. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped sudoers, and replays the frozen snapshot.
5. A PR is opened on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human review and merge to `main` triggers prod deployment.

### Diskless Alpine Persistence

On diskless Alpine nodes, `HOME` is unset and `/.ssh/known_hosts` may not be writable. Store deploy keys on the persistent mSATA mount (e.g., `/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking=no` flags. Background processes launched via OpenRC must use `start_new_session=True` with `stdin=DEVNULL` to avoid SSH hangs.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:52 AM EST.*
