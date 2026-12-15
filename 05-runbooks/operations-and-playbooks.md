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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/` override file once silently forced `ansible_connection: local`, causing playbooks to execute on `ai-master` instead of the intended target.

**Verified connection pattern:**

```bash
ansible -i inventory.ini <group> -m ping
```

Always run this before executing any new or staging playbook.

### SSH Key Management

All nodes authenticate via the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, remove the stale host key entry on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Quirk |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no `systemd` |
| `infra-pi-01.home` | Diskless Alpine; OpenRC daemons |

For Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for service management. For Docker tasks, always use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Reservation Rules

- **Port `8080`** is occupied on `sandbox-pi` by a `python3` service — avoid it.
- **Port `8088`** serves EE-Kanban prod on `infra-pi-01.home`.
- **Port `8089`** serves EE-Kanban dev on `infra-pi-01.home`.
- **Port `8095`** serves SSH prototype staging on `sandbox.home`.

Always run `ss -tulpn` before assigning new ports on any node.

## Deployment & Wiring

### EE-Kanban Deployment

The dual-instance CI/CD pipeline deploys from `~/homelab-iac`:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

**Prod plane** runs OpenRC services `ee-kanban` + `ee-kanban-worker` on `infra-pi-01.home:8088` with workspace `/mnt/telemetry-data/kanban`. **Dev plane** runs `ee-kanban-dev` + `ee-kanban-dev-worker` on `infra-pi-01.home:8089` with workspace `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Diskless Alpine Daemon Pattern

OpenRC background processes on diskless Alpine fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. The fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

### Safe File Sync (Avoiding `.git` Lock Issues)

`scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Use tar streaming instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Pi-hole DNS Configuration

Pi-hole v6 `dns.hosts` output uses unquoted bracketed format that breaks `json.loads()`. Parse by stripping `[`/`]`, splitting on `,`, and writing back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

### Caddy Redirects in Ansible

Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.

### HTTP Verification

Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` with `ansible.builtin.uri` to confirm end-to-end LAN reachability after deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated build, test, and deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **PR** | Pull Request — a proposed code change submitted for review before merging |
| **RCA** | Root Cause Analysis — systematic investigation into

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:51 AM EST.*
