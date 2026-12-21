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

SSH keys use the dedicated homelab identity: `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are provisioned on all managed nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless, `apkovl` overlay |
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, no target tasks |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` order.

### Port Reservations

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Use `8088` for sandbox staging. Always run `ss -tulpn` before assigning new ports.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a two-plane architecture on `infra-pi-01.home`:

| Plane | Port | Services | Ingress |
|---|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + worker | `kanban.home` |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + worker | `kanban-dev.home` |

**Deploy commands** (run from `~/homelab-iac`):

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

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes the project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then:

1. Checks out `fix/<rca-id>` in the harness repo, patches the modular file, and runs `pytest -v`
2. Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts Dev services via scoped `sudoers`
3. Loads the frozen snapshot into Dev and verifies the failing task reaches `Done`
4. Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`)

### Operational Gotchas

- **Diskless Alpine `HOME`**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` flags.
- **`scp -r` on git repos**: Overwriting read-only `.git/objects/*` (`0444`) fails. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill -f` matches its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: `pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back as a proper JSON array.

### Pre-Flight Checklist

Before running any new playbook against a staging node:

```bash
ansible -i inventory.ini <target-group> -m ping
```

This confirms SSH connectivity and correct `ansible_connection` resolution before any state-changing tasks execute.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative, version-controlled files |
| **OpenRC** | A dependency-based init system used by Alpine Linux (

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:15 PM EST.*
