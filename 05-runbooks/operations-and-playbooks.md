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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced playbooks to execute on `ai-master` instead of the intended target.

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is the canonical key deployed across all nodes. Passwordless SSH and `sudo` are verified prerequisites before any playbook run.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless; `apkovl` persistence |

On `appliance-pi` and `infra-pi-01`, there is no `systemd` — use `ansible.builtin.service` with OpenRC. Docker modules must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses `8088:80`. Always run `ss -tulpn` before assigning new ports.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | `infra-pi-01.home:8088` |
| `-e target_env=dev` | `infra-pi-01.home:8089` |
| `-e git_branch=fix/<br>` | Dev with PR branch |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `-dev` suffixes and workspace `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` patches and runs `pytest -v`, then replays against the live Dev instance (`:8089`). A GitHub PR is opened via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — always run before any playbook.
2. **SSH key verification**: If host key changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.
3. **Port audit**: `ss -tulpn` on target to confirm no conflicts.

### Common Deployment Patterns

**Container deployment** (sandbox staging):
```bash
ansible-playbook -i inventory.ini playbook.yml --limit sandbox
```
Use `community.docker.docker_container` with port mappings in `HOST:CONTAINER` format. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

**EE-Kanban production deploy**:
```bash
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
```

**Pi-hole DNS updates**: `playbooks/pihole.yml` is the source of truth. Pi-hole v6 `dns.hosts` format requires stripping brackets and splitting on commas — `json.loads()` fails on raw `pihole-FTL --config dns.hosts` output.

### Known Gotchas

- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **`scp -r` on git-initialized dirs**: Read-only `.git/objects/*` files cause failures. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote command strings match their own process. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.
- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with exit `255`. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `-o` flags.

### Ticket Hygiene

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **RCA** | Root Cause Analysis — systematic investigation to identify the origin of a bug or failure |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant document context |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLA** | Three-Letter Acronym — abbreviations formed from initial letters of each word |
| **OpenRC** | Dependency-based init system used by Alpine Linux (

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:17 AM EST.*
