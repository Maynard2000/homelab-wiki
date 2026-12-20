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

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. If a host key changes after a rebuild, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes`, and commit with `git_sync`.

### Docker & Port Conventions

When deploying containers via Ansible, use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax. Always check `ss -tulpn` before assigning ports — port `8080` is reserved on `sandbox-pi` by an existing Python service. Use `8088` for sandbox staging. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` with `ansible.builtin.uri`.

### Alpine Linux Targets

Alpine nodes (`appliance-pi`, `infra-pi-01`) use `apk` + OpenRC with no `systemd`. Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Diskless Alpine nodes persist state via `apkovl` overlays committed to `pihole.home`. OpenRC background processes require explicit `HOME` and writable `known_hosts` — store deploy keys on persistent mounts like `/mnt/telemetry-data/kanban/.ssh/`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + worker |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + worker |

Deploy commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Workspace paths: `/mnt/telemetry-data/kanban` (prod), `/mnt/telemetry-data/kanban-dev` (dev). Ingress routes `kanban.home` and `kanban-dev.home` through Caddy to `https://maynard-homelab.dev`.

### Self-Healing PR Pipeline

The automated RCA loop triggers when a task hits `3/3 ESCALATED`. The `worker.py` classifies the bug as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, syncs to Dev (`:8089`), replays the frozen snapshot, and opens a GitHub PR via `GITHUB_TOKEN`. Human review and merge to `main` completes the cycle.

### Common Deployment Gotchas

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill` matches its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Pre-Flight Checklist

1. Verify SSH connectivity: `ansible -i inventory.ini <group> -m ping`
2. Confirm `ansible_connection: ssh` in both `hosts.yml` and any `host_vars` files
3. Check port availability on target: `ss -tulpn`
4. For Alpine targets: confirm `apk` packages and OpenRC service names
5. For container deploys: validate image supports target architecture (`linux/arm64` for Pi nodes)

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before fixing it |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **`apkovl`** | Alpine Package Overlay — a tarball that persists filesystem changes on diskless Alpine installations |
| **`apkovl

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:45 PM EST.*
