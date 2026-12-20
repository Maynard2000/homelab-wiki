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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to execute locally on `ai-master` instead of reaching `sandbox-pi` (`192.168.1.99`).

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with passwordless `sudo` enabled.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `ansible.builtin.service` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless; `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management — no `systemd` is available. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses `8088:80`. Always run `ss -tulpn` before assigning new ports.

### EE-Kanban Dual-Instance Architecture

The EE-Kanban deployment runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace Path |
|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

Both planes use OpenRC services (`ee-kanban` + `ee-kanban-worker` for prod; `ee-kanban-dev` + `ee-kanban-dev-worker` for dev). Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `ai-master`:

```bash
# Prod deploy
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev deploy
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Always verify connectivity first: `ansible -i <inventory> <group> -m ping`.

### Pre-Flight Checks

1. Confirm `ansible_connection: ssh` in both `hosts.yml` and any `host_vars` files.
2. Verify SSH key is installed: `ssh-copy-id maynard@<target-ip>`.
3. Check port availability with `ss -tulpn` on the target.
4. For Docker deployments, confirm image architecture matches target (`linux/arm64` for Pis).

### Known Gotchas & Fixes

- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.
- **`scp -r` on git-initialized directories**: Fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill` can kill its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on comma, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with exit `255`. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `-o StrictHostKeyChecking` options.

### Self-Healing PR Pipeline (EE-Kanban)

Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, replays against the Dev plane on `:8089`, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Inventory Updates

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing and analysis. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:41 PM EST.*
