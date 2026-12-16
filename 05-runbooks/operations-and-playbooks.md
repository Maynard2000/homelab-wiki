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

SSH key authentication uses the dedicated homelab key at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Images must support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC) | No `systemd`; use `apk` + `service` |
| `infra-pi-01.home` | Alpine (OpenRC) | Diskless; `apkovl` overlay persistence |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port `8080` is reserved on `sandbox-pi` — use `8088` or higher for staging.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod plane (`:8088`) |
| `-e target_env=dev` | Dev plane (`:8089`) |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` + `ee-kanban-dev-worker` at `/mnt/telemetry-data/kanban-dev`. Persistence is maintained by committing OpenRC scripts and config into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

Before any playbook run, verify connectivity:

```bash
ansible -i inventory.ini <group> -m ping
```

Check port availability on target nodes with `ss -tulpn` before assigning container ports. Docker port mappings follow `HOST:CONTAINER` syntax.

### SSH Host Key Management

When a node's IP changes or host keys rotate, remove the stale entry on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Diskless Alpine Deployment Patterns

For diskless Alpine nodes like `infra-pi-01.home`, deploy keys must live on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`). OpenRC background processes fail with exit code `255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable — always pass explicit key paths and `StrictHostKeyChecking` options.

When copying project directories, avoid `scp -r` on git-initialized repos (read-only `.git/objects` cause failures). Instead stream via:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: tasks hitting `3/3 ESCALATED` trigger snapshot capture, branch creation (`fix/<rca-id>`), pytest validation, live Dev replay on `:8089`, and GitHub PR creation via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`). Human review and merge to `main` completes the cycle.

### Jinja2 & Shell Escaping Gotchas

When passing Caddy redirect strings containing `{uri}` inside `ansible -m shell -a`, Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings. For Pi-hole v6 `dns.hosts` config, strip bracket notation and write back as a proper JSON array via `pihole-FTL --config`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **RCA** | Root Cause Analysis — automated classification of task failures to identify whether the bug is in the project or the harness |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **apkovl** | Alpine Package Overlay — a tarball preserving persistent state on diskless Alpine installations |
| **mSATA** | A compact SATA form factor used for SSD storage in embedded/single-board computers |
| **PR** | Pull Request — a proposed code change submitted for review before merging |
| **Hub-and-spoke** | Network topology where a central node (hub) manages and pushes config to distributed nodes (spokes) |
| **Flux-Resilient** | Design principle ensuring playbooks survive hardware changes by never hardcoding mutable state |
| **Scout & Surgeon** | A 3-tier distributed AST editing pipeline: scout (locate), draft (edit), apply (deploy) |
| **`apkovl` persistence** | Mechanism to survive reboots on

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:24 PM EST.*
