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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override with `ansible_connection: local` once caused playbooks to execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `ansible.builtin.service` |
| `infra-pi-01` (`.home`) | Alpine/OpenRC | Diskless; `apkovl` persistence |

### Docker & Module Gotchas

- Use `community.docker.docker_container` — `ansible.builtin.docker_container` is invalid.
- Docker port mappings follow `HOST:CONTAINER` format.
- Avoid port `8080` on `sandbox-pi` (occupied by `python3`); use `8088` instead.
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### EE-Kanban Dual-Instance Architecture

The EE-Kanban deployment runs two planes on `infra-pi-01`:

| Plane | Port | Workspace Path |
|---|---|---|
| Prod (`main` branch) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop` branch) | `8089` | `/mnt/telemetry-data/kanban-dev` |

OpenRC services (`ee-kanban`, `ee-kanban-worker`, `ee-kanban-dev`, `ee-kanban-dev-worker`) are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. Ingress routes `kanban.home` and `kanban-dev.home` through Caddy to `https://maynard-homelab.dev`.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `~/homelab-iac`:

```bash
# EE-Kanban Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# EE-Kanban Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Verification

Before running any new staging playbook, always ping the target:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Diskless Alpine Persistence

On `infra-pi-01`, all OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into the `apkovl` overlay tarball stored on `pihole.home`. This survives reboots on the diskless node.

### Self-Healing PR Pipeline

The automated RCA loop triggers when a task hits `3/3 ESCALATED`:

1. `worker.py` classifies the bug as `project` vs `harness`.
2. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the task reaches `Done`.
5. A PR is opened on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`).

### Common Deployment Pitfalls

- **`pkill -f` self-termination**: Remote `pkill` commands can match their own SSH shell. Fix: pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 errors. Fix: use `ansible -m script` or `blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items. Fix: strip brackets, split on `,`, write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Headless Daemon Prerequisite

Before the EE-Kanban runner activates, save LLM settings in **⚙️ Settings** at least once so `/mnt/telemetry-data/kanban/config.json` exists on disk. Then toggle **🤖 Daemon: ON** to set `runner_active: true` in `.board_state.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **RCA** | Root Cause Analysis — the process of

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:01 PM EST.*
