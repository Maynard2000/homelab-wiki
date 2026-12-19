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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to silently execute on `ai-master` instead of the intended target.

**Verified connection pattern:**

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Always run a ping test before executing new staging playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01` (`home:8088`) | Diskless Alpine | OpenRC, `apkovl` persistence |

- **`appliance-pi`**: Uses `apk` package manager and OpenRC init (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service` modules.
- **`sandbox-pi`**: Port `8080` is reserved (existing `python3` service). Use `8088` for staging. Docker module must be `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` format.
- **`infra-pi-01`**: Diskless Alpine node. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### SSH Key Management

The homelab SSH key is `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` and `appliance-pi` connect via passwordless SSH using this key. When a node's IP changes, run:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod (`:8088`) |
| `-e target_env=dev` | Dev (`:8089`) |
| `-e git_branch=fix/<branch>` | Specific PR to Dev |

Prod runs `ee-kanban` + `ee-kanban-worker` on port `8088`. Dev runs `ee-kanban-dev` + `ee-kanban-dev-worker` on port `8089`. Both use workspace under `/mnt/telemetry-data/`.

### Caddy & DNS Integration

When writing Caddy redirect rules containing `{uri}` inside Ansible shell strings, Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings. Pi-hole v6 `dns.hosts` format requires stripping brackets and splitting on commas before JSON parsing — keep `playbooks/pihole.yml` as the source of truth.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| Sandbox staging | `sandbox-pi` (`192.168.1.99`) | `8088` |
| SSH prototype | `sandbox.home` | `8095` |

### Self-Healing PR Pipeline

The automated RCA (Root Cause Analysis) loop operates as follows:

1. **Escalation**: Any task hitting `3/3 ESCALATED` triggers `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot**: For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. **Branch & Test**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. **Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
5. **PR & Merge**: Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys `target_env=prod`.

### Diskless Alpine Daemon Prerequisites

OpenRC background processes on diskless Alpine require explicit `HOME` and writable `known_hosts`. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no` to avoid `exit status 255` failures.

### File Transfer Pattern

Avoid `scp -r` for git-initialized directories (read-only `.git/objects/*` files cause failures). Use:

```bash
tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>
```

### HTTP Verification

Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` in playbooks. Check `ss -tulpn` before assigning sandbox ports to avoid conflicts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:25 AM EST.*
