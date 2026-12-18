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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to silently execute on `ai-master` instead of the intended target.

**Verified connection targets:**

| Host | OS / Role | SSH Key |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container sandbox | `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC, busybox | `id_ed25519_homelab` |
| `ai-master` (`192.168.1.102`) | Control node | local |

Before running any new playbook, always verify connectivity:

```bash
ansible -i inventory.ini <group> -m ping
```

### Platform-Specific Module Rules

- **Alpine Linux** (`appliance-pi`): Uses `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management.
- **ARM64 Raspberry Pi** (`sandbox-pi`): Always verify container images support `linux/arm64` before deploying.
- **Docker containers**: Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` format.

### Port Reservations & Conflicts

Port `8080` on `sandbox-pi` (`192.168.1.99`) is occupied by an existing `python3` service. Sandbox staging uses port `8088:80` instead. Always run `ss -tulpn` before assigning new ports. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

### EE-Kanban Deployment Planes

The EE-Kanban service runs as a dual-instance setup on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main` branch) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop` branch) | `8089` | `/mnt/telemetry-data/kanban-dev` |

Deployment commands from `~/homelab-iac`:

```bash
# Deploy Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence for Alpine OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### SSH Key Management

If a node's IP changes, remove the stale host key on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Known Deployment Gotchas

1. **Diskless Alpine `HOME` & `known_hosts`**: OpenRC background processes fail with `exit status 255` when `HOME` is unset. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

2. **`scp -r` on git-initialized directories**: Subsequent deploys fail on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.

3. **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.

4. **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur when passing `redir https://...{uri}` inline. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead.

5. **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Self-Healing PR Pipeline (EE-Kanban)

Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs. For harness bugs, the pipeline:

1. Freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`
2. Checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`
3. Syncs to Dev (`:8089`), restarts services via scoped sudoers, replays the frozen snapshot
4. Opens a PR on GitHub via `GITHUB_TOKEN` for human review and merge

### Operational Runbook Index

Runbook documentation is stored in `~/homelab-iac/docs/` and tracked by the wiki planner (`lab-runner/tools/_wiki_planner.py`). The planner watches `docs/` for changes and indexes service subjects from `profile_infra.yaml` node definitions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:47 AM EST.*
