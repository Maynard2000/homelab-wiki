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

**Verified connection targets:**

| Host | IP | OS / Notes |
|---|---|---|
| `ai-master` | `192.168.1.102` | Control node, SSH key source |
| `sandbox-pi` | `192.168.1.99` | ARM64 Pi, container staging |
| `appliance-pi` | `192.168.1.167` | Alpine, OpenRC, busybox |
| `infra-pi-01.home` | — | EE-Kanban prod/dev host |

SSH authentication uses the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are active on sandbox and appliance nodes. Always verify connectivity before running playbooks:

```bash
ansible -i inventory.ini <group> -m ping
```

### OS-Specific Module Selection

Different nodes require different package managers and service managers:

- **ARM64 Raspberry Pi** (`sandbox-pi`): Standard `apt`/`systemd`. Always verify container images support `linux/arm64`.
- **Alpine Linux** (`appliance-pi`, `infra-pi-01`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` present.
- **Docker containers**: Use `community.docker.docker_container` — never `ansible.builtin.docker_container` (invalid module). Port mappings follow `HOST:CONTAINER` syntax.

### Port Reservations & Conflicts

Port `8080` on `sandbox-pi` (`192.168.1.99`) is occupied by an existing `python3` service. Sandbox staging uses port `8088:80` instead. Always run `ss -tulpn` before assigning new ports.

### EE-Kanban Dual-Instance Architecture

The EE-Kanban deployment runs two isolated planes on `infra-pi-01.home`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + worker |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + worker |

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`, all committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `ai-master`:

```bash
# Deploy EE-Kanban production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy EE-Kanban dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Known Deployment Gotchas

1. **Diskless Alpine `HOME` issue**: OpenRC background processes fail with exit `255` because `HOME` is unset. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

2. **`scp -r` on git-initialized directories**: Subsequent deploys fail on read-only `.git/objects/*` files. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.

3. **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Fix: pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

4. **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Fix: use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings.

5. **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Fix: strip brackets, split on commas, write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Self-Healing PR Pipeline (EE-Kanban)

When a task hits `3/3 ESCALATED`, `worker.py` classifies it as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`
3. Patched code syncs to Dev (`:8089`), restarts services via scoped sudoers, replays the frozen snapshot
4. Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`)
5. Human reviews, merges to `main`, pulls on `ai-master`, deploys `target_env=prod`

### SSH Key Rotation

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:46 PM EST.*
