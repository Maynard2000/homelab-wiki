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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced playbooks to execute on `ai-master` instead of the intended target. Always verify connectivity before running playbooks:

```bash
ansible -i inventory.ini <group> -m ping
```

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01` (`home:8088`) | Alpine / OpenRC | Diskless, `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management — there is no `systemd`. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.

### Port Allocation

Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` for sandbox staging. Always check `ss -tulpn` before assigning new ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` with `ansible.builtin.uri`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs a prod/dev split on `infra-pi-01`:

| Instance | Port | Branch | Ingress |
|---|---|---|---|
| Prod | `8088` | `main` | `kanban.home` |
| Dev | `8089` | `develop` | `kanban-dev.home` |

Deploy commands from `~/homelab-iac`:

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`, all committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

The automated RCA (Root Cause Analysis) loop works as follows:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify bugs. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Diskless Alpine Gotchas

OpenRC background processes on diskless Alpine fail with `exit status 255` because `HOME` is unset or `/.ssh/known_hosts` is not writable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

When copying git-initialized directories, avoid `scp -r` (it fails on read-only `.git/objects/*` files with mode `0444`). Instead, stream via:

```bash
tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>
```

For `pkill -f` self-termination issues in SSH background commands, pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`.

### Pi-hole DNS Configuration

Pi-hole v6 `dns.hosts` format prints unquoted bracketed items that break `json.loads()`. Strip `[` / `]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

### Caddy & Ansible Template Conflicts

Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code |
| **DNS** | Domain Name System

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:16 PM EST.*
