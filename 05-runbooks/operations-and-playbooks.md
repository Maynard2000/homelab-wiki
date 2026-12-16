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

SSH key authentication uses the dedicated homelab key at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux | `apk` + OpenRC, no `systemd` |
| `infra-pi-01.home` | Alpine (diskless) | OpenRC daemons, `apkovl` overlay |

For Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses port `8088` instead. Always run `ss -tulpn` before assigning new ports. EE-Kanban uses:

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| SSH prototype staging | `sandbox.home` | `8095` |

### EE-Kanban CI/CD Architecture

The EE-Kanban deployment uses a dual-instance model with self-healing PR pipeline:

- **Repository (`ai-master`)**: `~/ee-kanban-runner`, branches `main` (Prod), `develop` (Dev), `fix/*` (automated RCA patches).
- **Prod Plane**: OpenRC services `ee-kanban` + `ee-kanban-worker`, workspace `/mnt/telemetry-data/kanban`, ingress `kanban.home`.
- **Dev Plane**: OpenRC services `ee-kanban-dev` + `ee-kanban-dev-worker`, workspace `/mnt/telemetry-data/kanban-dev`, ingress `kanban-dev.home`.
- **Persistence**: OpenRC scripts and configs committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Running Playbooks

Standard invocation pattern:

```bash
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Always verify connectivity first: `ansible -i <inventory> <group> -m ping`.

### Self-Healing PR Pipeline

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads frozen snapshot, verifies task reaches `Done`.
4. **Pull Request & Human Merge**: Opens PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, deploy prod.

### Diskless Alpine Daemon Gotchas

OpenRC background processes on diskless Alpine fail with `exit status 255` because `HOME` is unset or `/.ssh/known_hosts` is not writable. Fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

### Known Pitfalls & Fixes

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote command string matches its own process. Filter by PID (`int(p) != os.getpid()`) and launch with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 template errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on comma, write back via `pihole-FTL --config`.

### Host Key Troubleshooting

If a node's IP changes or host key rotates, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:52 AM EST.*
