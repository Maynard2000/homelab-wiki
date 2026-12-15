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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override with `ansible_connection: local` once caused playbooks to execute on `ai-master` instead of the intended target.

The SSH key used across the cluster is `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless, `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| EE-Kanban Staging | `sandbox.home` | `8095` |

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service — avoid it. Always check `ss -tulpn` before assigning sandbox ports.

### EE-Kanban CI/CD Architecture

The EE-Kanban deployment uses a dual-instance model on `infra-pi-01.home`:

- **Prod plane** (`:8088`): OpenRC services `ee-kanban` + `ee-kanban-worker`, workspace `/mnt/telemetry-data/kanban`, ingress `kanban.home`.
- **Dev plane** (`:8089`): OpenRC services `ee-kanban-dev` + `ee-kanban-dev-worker`, workspace `/mnt/telemetry-data/kanban-dev`, ingress `kanban-dev.home`.

Persistence is maintained via `infra-pi-01.apkovl.tar.gz` on `pihole.home`, which stores OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `ai-master`:

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Verification

Before running any playbook against a new or staging node, always verify connectivity:

```bash
ansible -i inventory.ini <group> -m ping
```

This catches connection misconfigurations (e.g., `ansible_connection: local` overrides) before they cause unintended local execution.

### Known Gotchas & Fixes

1. **Caddy `{uri}` in Ansible shell strings**: Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

2. **`scp -r` on git-initialized directories**: Subsequent deploys fail on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.

3. **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

4. **Pi-hole v6 `dns.hosts` format**: `pihole-FTL --config dns.hosts` prints unquoted bracketed items. Strip `[`/`]`, split on `,`, and write back as a JSON array.

5. **Diskless Alpine `HOME` unset**: OpenRC background processes fail with exit status 255. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies it as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, replays against Dev (`:8089`), and opens a PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### SSH Key Rotation

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
|

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:17 AM EST.*
