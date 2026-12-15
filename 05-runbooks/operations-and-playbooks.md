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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Images must support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC) | No `systemd`; use `apk` + `community.general.apk` |
| `infra-pi-01.home` | Alpine (OpenRC) | Diskless; state in `apkovl` overlay |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` instead.
- Verify open ports with `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint checks should use `delegate_to: localhost` to verify LAN reachability from `ai-master`.

### `profile_infra.yaml`

This file declares node roles and intended services. The `_wiki_planner.py` tool reads it at runtime, iterating `nodes` to generate per-host wiki pages. It must never contain hardware-specific mutable state.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban application runs two instances on `infra-pi-01.home`:

| Instance | Port | Workspace | Ingress |
|---|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` | `kanban.home` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` | `kanban-dev.home` |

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

OpenRC services (`ee-kanban`, `ee-kanban-worker`, `ee-kanban-dev`, `ee-kanban-dev-worker`) and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies it as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, syncs to the Dev plane, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Diskless Alpine Deployment Patterns

Deploying to diskless Alpine nodes requires special handling:

1. **SSH keys** must live on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) since OpenRC background processes lack a writable `HOME`.
2. **File copying** uses `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` conflicts.
3. **Process management** avoids `pkill -f` self-termination by passing a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

### Pre-Flight Checks

Before running any playbook against a new or changed node:

```bash
ansible -i inventory.ini <group> -m ping
```

This confirms SSH connectivity and correct `ansible_connection` settings. Always check for stale `host_vars` overrides that could redirect execution to the wrong host.

### Pi-hole DNS Integration

`pihole.yml` manages DNS entries. Pi-hole v6's `dns.hosts` format prints unquoted bracketed items that break `json.loads()`. The fix strips `[`/`]`, splits on `,`, and writes back via `pihole-FTL --config dns.hosts '<json_array>'`. The playbook remains the source of truth for DNS state.

### Caddy & Jinja2 Conflicts

Passing Caddy redirect syntax (`redir https://...{uri}`) inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:38 AM EST.*
