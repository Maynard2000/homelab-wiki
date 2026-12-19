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

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are active on sandbox and appliance nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `ansible.builtin.service` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless; `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services — `systemd` modules will not work. On `sandbox-pi`, avoid port `8080` (already bound by a Python service); use `8088` or higher. Always check `ss -tulpn` before assigning sandbox ports.

### Docker Module Usage

Use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist. Docker port mappings follow `HOST:CONTAINER` syntax. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` using `ansible.builtin.uri`.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment-specific deploys:

| Command | Target |
|---|---|
| `-e target_env=prod` | `infra-pi-01.home:8088` |
| `-e target_env=dev` | `infra-pi-01.home:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev runs `ee-kanban-dev` + `ee-kanban-dev-worker` with workspace `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a target, always ping first:

```bash
ansible -i inventory.ini <group> -m ping
```

This catches connection issues, stale `host_vars`, and SSH key problems before destructive tasks execute.

### Port Assignments

| Service | Port | Host |
|---|---|---|
| EE-Kanban Prod | `8088` | `infra-pi-01.home` |
| EE-Kanban Dev | `8089` | `infra-pi-01.home` |
| Sandbox staging | `8088` | `sandbox-pi` |
| SSH prototype | `8095` | `sandbox.home` |

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated self-healing loop:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness`. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, and deploy `target_env=prod`.

### Common Deployment Gotchas

- **Diskless Alpine `HOME` issue**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `-o` flags.
- **`scp -r` on git repos**: Overwriting read-only `.git/objects/*` files fails. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill` can kill its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax conflicts. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### IaC Gate & Wiki Planning

The `iac_gate.py` module validates inventory changes before commit. The `_wiki_planner.py` tool scans `docs/` for runbook updates and generates per-node wiki pages from `profile_infra.yaml` node definitions, ensuring documentation stays synchronized with infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

|

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:57 PM EST.*
