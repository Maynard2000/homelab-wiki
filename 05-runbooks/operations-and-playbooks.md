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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override with `ansible_connection: local` once caused playbooks to silently execute on `ai-master` instead of the intended target.

SSH keys use the dedicated homelab identity at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC) | Use `community.general.apk`, no systemd |
| `infra-pi-01` (`pihole.home`) | Alpine (OpenRC) | Diskless; persist via `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for package management and `ansible.builtin.service` (not `systemd`). Docker containers must use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses `8088` instead. Always run `ss -tulpn` before assigning new ports. Docker port mappings follow `HOST:CONTAINER` syntax.

### EE-Kanban Dual-Instance Architecture

The EE-Kanban deployment runs two planes on `infra-pi-01`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + `ee-kanban-worker` |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + `ee-kanban-dev-worker` |

Workspaces are `/mnt/telemetry-data/kanban` (prod) and `/mnt/telemetry-data/kanban-dev` (dev). OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence across reboots.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `~/homelab-iac`:

```bash
# EE-Kanban Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# EE-Kanban Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Always verify connectivity first: `ansible -i <inventory> <group> -m ping`.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA (Root Cause Analysis) loop:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Operational Gotchas

- **Diskless Alpine `HOME` issue**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git` directories**: Read-only `.git/objects/*` files (`0444`) cause failures on re-deploy. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill -f` matches its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Manual Project Porting (Prod → Dev)

```bash
ssh maynard@infra-pi-01.home \
  "python3 /mnt/telemetry

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:44 AM EST.*
