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
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | No `systemd`; use `apk` |
| `infra-pi-01` (diskless) | Alpine/OpenRC | `apkovl` overlay persistence |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management — `systemd` modules will not work. On `sandbox-pi`, avoid port `8080` (already bound by a `python3` service); use `8088` or higher. Always check `ss -tulpn` before assigning sandbox ports.

### Docker Module Usage

The correct module is `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist. Docker port mappings follow `HOST:CONTAINER` syntax. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` using `ansible.builtin.uri`.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban system runs two planes on `infra-pi-01`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main` branch) | `8088` | `ee-kanban` + worker |
| Dev (`develop` branch) | `8089` | `ee-kanban-dev` + worker |

**Deploy commands** (from `~/homelab-iac`):

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Workspace paths: `/mnt/telemetry-data/kanban` (prod), `/mnt/telemetry-data/kanban-dev` (dev). Ingress routes `kanban.home` and `kanban-dev.home` through Caddy to `https://maynard-homelab.dev`.

### Persistence on Diskless Alpine

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. This overlay filesystem survives reboots on diskless nodes.

### Self-Healing PR Pipeline

1. **Escalation**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot & Branch**: `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **PR & Merge**: Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys `target_env=prod`.

### Common Deployment Gotchas

- **`scp -r` on git repos**: Overwrites read-only `.git/objects/*` (`0444`). Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own process. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Pre-Flight Checklist

Before running any new playbook against a remote node:

1. Verify `ansible_connection` is `ssh` (not `local`) in both `hosts.yml` and any `host_vars`.
2. Run `ansible -i <inventory> <group> -m ping` to confirm connectivity.
3. Check `ss -tulpn` on the target for port conflicts.
4. Confirm container images support the target architecture (`linux/arm64` for Pis).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:29 AM EST.*
