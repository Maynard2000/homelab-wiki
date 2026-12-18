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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Quirks |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no systemd |
| `infra-pi-01.home` | Diskless Alpine; mSATA mount |

For `appliance-pi`, use `community.general.apk` and `ansible.builtin.service` (OpenRC). Docker containers must use `community.docker.docker_container` — `ansible.builtin.docker_container` is invalid.

### Port Assignments

| Service | Port | Notes |
|---|---|---|
| EE-Kanban Prod | `8088` | `infra-pi-01.home` |
| EE-Kanban Dev | `8089` | `infra-pi-01.home` |
| Sandbox staging | `8088` | Avoid `8080` on `.99` |
| SSH prototype | `8095` | `sandbox.home` staging |

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Always run `ss -tulpn` before assigning sandbox ports.

## Deployment & Wiring

### EE-Kanban Deployment

The dual-instance CI/CD pipeline deploys to `infra-pi-01.home` with separate prod and dev planes:

- **Prod (`main` branch):** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev (`develop` branch):** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **Specific PR branch:** Add `-e git_branch=fix/<branch>`

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` on port `8088` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this on port `8089` with workspace `/mnt/telemetry-data/kanban-dev`. Persistence is maintained by committing OpenRC scripts and config into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, syncs to the Dev plane, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Diskless Alpine Gotchas

OpenRC background processes on diskless Alpine fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

When copying git-initialized directories, avoid `scp -r` (fails on read-only `.git/objects/*`). Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.

### Pi-hole DNS Configuration

Pi-hole v6 `dns.hosts` format prints unquoted bracketed items that break `json.loads()`. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

### Caddy & Ansible Template Conflicts

Passing Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

### Pre-Flight Checklist

1. Verify `ansible_connection: ssh` in inventory and no stale `host_vars` overrides.
2. Ping target: `ansible -i inventory.ini <group> -m ping`.
3. Check port availability with `ss -tulpn` on target.
4. Confirm SSH key is installed via `ssh-copy-id`.
5. For HTTP verification, delegate to `localhost` (`ai-master`) using `delegate_to: localhost`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipelines |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative config files |
| **NIC** | Network Interface Card — hardware providing network connectivity |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces systemd) |
| **PR** | Pull Request — a request to merge code changes into a main branch |
| **RCA** | Root Cause Analysis — systematic investigation of a failure's origin |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **TLA** | Three-Letter Acronym — abbreviated term like "DNS" or "PR"

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:15 AM EST.*
