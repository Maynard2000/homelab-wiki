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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override on `sandbox-pi` once caused playbooks to execute locally on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with passwordless `sudo` enabled.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `ansible.builtin.service` |
| `infra-pi-01` (`home:8088`) | Diskless Alpine | OpenRC, `apkovl` persistence |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management — there is no `systemd`. Docker modules must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Reserved Ports

Port `8080` on `sandbox-pi` is occupied by a `python3` service. Always run `ss -tulpn` before assigning sandbox ports. The staging port `8088` is used instead for container tests.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e target_env=dev -e git_branch=fix/<branch>` | Specific PR to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) with workers, workspaces at `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev` respectively. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new or modified node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: `ss -tulpn` on the target to avoid binding conflicts.
3. **`host_vars` audit**: Ensure no stale `host_vars/<node>.yml` overrides `ansible_connection` to `local`.
4. **Known hosts**: If a node's IP changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` and commit with `git_sync`.

### Self-Healing PR Pipeline (EE-Kanban)

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs, the pipeline:

1. Freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. Checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`.
3. Syncs to Dev (`:8089`), restarts services via scoped `sudoers`, replays the frozen snapshot, and verifies the task reaches `Done`.
4. Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews and merges to `main`, then deploys prod.

### Diskless Alpine Gotchas

- **OpenRC `HOME` unset**: Background processes fail with `exit status 255`. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures on re-deploy. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: The remote command string matches its own process. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

### Caddy & Pi-hole Integration

- Passing `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors. Use `ansible -m script` or `blockinfile` instead.
- Pi-hole v6 `dns.hosts` output is unquoted bracketed text, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as source of truth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before applying a fix. |
| **RAG** | Retrieval-Augmented Generation — augmenting an LLM's context with relevant documents before generating a response. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., DNS, SSH). |
| **OpenRC** | A dependency-based init system

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:13 PM EST.*
