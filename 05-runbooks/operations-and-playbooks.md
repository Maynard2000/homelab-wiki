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

**Verified connection pattern:**

```bash
ansible -i inventory.ini <group> -m ping
```

Always run this before executing new staging playbooks.

### SSH Key Management

The homelab uses a dedicated Ed25519 key (`~/.ssh/id_ed25519_homelab`) for Ansible operations. When a node's IP changes, remove the stale host key entry:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Images must support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC) | No `systemd`; use `community.general.apk` |
| `infra-pi-01.home` | Alpine (OpenRC) | Diskless; state in `apkovl` overlay |

On `sandbox-pi`, port `8080` is occupied by an existing `python3` service. Use `8088` or higher for container bindings. Docker module must be `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace | Branch |
|---|---|---|---|
| Prod | `8088` | `/mnt/telemetry-data/kanban` | `main` |
| Dev | `8089` | `/mnt/telemetry-data/kanban-dev` | `develop` |

Deployment commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

## Deployment & Wiring

### Ports & Ingress Routing

| Service | Host | Port | Ingress |
|---|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` | `kanban.home` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` | `kanban-dev.home` |
| Sandbox staging | `sandbox.home` | `8095` | — |

External access routes through `https://maynard-homelab.dev`. Caddy handles TLS termination and reverse-proxy rules.

### OpenRC Service Management (Alpine Nodes)

Alpine nodes use OpenRC, not systemd. Services are managed via `ansible.builtin.service`. For EE-Kanban, OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home` — ensuring state survives diskless reboots.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the file, runs `pytest -v`
3. Patched code syncs to Dev (`:8089`), restarts services via scoped sudoers, replays the frozen snapshot
4. Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`)
5. Human reviews, merges to `main`, pulls on `ai-master`, deploys `target_env=prod`

### Common Deployment Gotchas

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The pattern matches the SSH command itself. Filter by PID (`int(p) != os.getpid()`) and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed syntax, not valid JSON. Strip brackets, split on commas, write back as a proper JSON array.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **RCA

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:08 PM EST.*
