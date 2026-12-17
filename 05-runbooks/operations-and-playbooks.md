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

| Node | OS / Quirks |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no `systemd` |
| `ai-master` (`192.168.1.102`) | Control node; full Ansible |
| `infra-pi-01.home` | Diskless Alpine; mSATA mount |

For Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. For Docker tasks, always use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Discipline

Port `8080` is reserved on `sandbox-pi` by an existing `python3` service. Sandbox staging uses `8088:80` for container mappings. Docker port mappings follow `HOST:CONTAINER` syntax. Always run `ss -tulpn` before assigning new ports.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment targeting via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | `infra-pi-01.home:8088` |
| `-e target_env=dev` | `infra-pi-01.home:8089` |
| `-e git_branch=fix/<name>` | Specific PR branch to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` + `ee-kanban-dev-worker` at `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a remote node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity.
2. **Host key conflicts**: If an IP changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`).
3. **Port availability**: `ss -tulpn` on target to confirm no collisions.

### Diskless Alpine Deployment Patterns

Diskless Alpine nodes present unique challenges:

- **HOME unset in OpenRC**: Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` flags.
- **Git directory copying**: Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead of `scp -r` to avoid read-only `.git/objects` permission errors.
- **Process management**: Pass Python snippets via `stdin` that filter `int(p) != os.getpid()` and launch with `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)` to avoid `pkill -f` self-termination.

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated RCA (Root Cause Analysis) loop:

1. Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
5. A PR opens on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human review and merge to `main` triggers prod deploy.

### Jinja2 & Template Gotchas

When passing Caddy redirect strings containing `{uri}` inside Ansible `-m shell -a`, Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings. For Pi-hole v6 `dns.hosts`, strip brackets from `pihole-FTL --config` output and write back as a proper JSON array.

### Git Sync & Ticket Hygiene

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Commit inventory and configuration changes via `git_sync` after any node discovery or connection fix.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **RCA** | Root Cause Analysis — automated process of identifying and fixing the origin of a failure |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:23 AM EST.*
