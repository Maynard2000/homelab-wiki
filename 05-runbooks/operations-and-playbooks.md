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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to execute locally on `ai-master` instead of SSH-ing to the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Inventory

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | DNS + apkovl persistence |

### Platform-Specific Modules

Different nodes require different Ansible modules. `sandbox-pi` runs ARM64 Linux with Docker — always verify container images support `linux/arm64` and use `community.docker.docker_container` (not the invalid `ansible.builtin.docker_container`). `appliance-pi` runs Alpine with `apk` + OpenRC (no `systemd`, busybox userland) — use `community.general.apk` and `ansible.builtin.service`.

### Port Assignments

| Host | Port | Service |
|---|---|---|
| `sandbox-pi` | `8088` | Staging container |
| `infra-pi-01.home` | `8088` | EE-Kanban prod |
| `infra-pi-01.home` | `8089` | EE-Kanban dev |
| `sandbox.home` | `8095` | SSH prototype staging |

Port `8080` on `sandbox-pi` is reserved — an existing `python3` service already listens there. Always check `ss -tulpn` before assigning sandbox ports.

## Deployment & Wiring

### EE-Kanban Deployment

The EE-Kanban service runs as a dual-instance setup on `infra-pi-01.home` with separate prod and dev planes. Deployment commands from `~/homelab-iac`:

- **Prod (`main` branch):** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev (`develop` branch):** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **Specific PR branch to Dev:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>`

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace at `/mnt/telemetry-data/kanban`. Dev runs `ee-kanban-dev` + `ee-kanban-dev-worker` at `/mnt/telemetry-data/kanban-dev`. Persistence is maintained by committing OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes the project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, syncs to the Dev plane, and opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`).

### Diskless Alpine Gotchas

OpenRC background processes on diskless Alpine fail with `exit status 255` because `HOME` is unset or `/.ssh/known_hosts` is not writable. The fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`.

When copying git-initialized project directories, `scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.

### Pi-hole v6 Configuration

`pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. The fix: strip `[` / `]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` updated as the source of truth.

### Caddy & Jinja2 Conflicts

Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

### Pre-Flight Checklist

1. Verify `ansible_connection` is `ssh` (never `local`) in both `hosts.yml` and any `host_vars` files.
2. Run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
3. Check `ss -tulpn` on target nodes to avoid port conflicts.
4. Confirm SSH key is installed via `ssh-copy-id` and `known_hosts` is current.
5. For Alpine targets, confirm `apk` availability and OpenRC service syntax.

## Learning Corner: Acronyms (TLAs)

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:32 AM EST.*
