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

**Verified node connection details:**

| Node | OS / Role | SSH Key |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | — |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, staging | `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | `id_ed25519_homelab` |
| `infra-pi-01.home` | Alpine, EE-Kanban | `id_ed25519` (mSATA) |

### Package Manager & Init System Differences

| Node | Package Mgr | Init System |
|---|---|---|
| `sandbox-pi` | `apt` | `systemd` |
| `appliance-pi` | `apk` | `OpenRC` |
| `infra-pi-01` | `apk` | `OpenRC` |

Alpine nodes require `community.general.apk` and `ansible.builtin.service` (not `systemd` module). Docker tasks must use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is reserved by an existing `python3` service. Always run `ss -tulpn` before assigning sandbox ports. Current assignments:

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| EE-Kanban Staging | `sandbox.home` | `8095` |
| Sandbox Nginx test | `sandbox-pi` | `8088` |

## Deployment & Wiring

### EE-Kanban Deployment Commands

From `~/homelab-iac`:

- **Prod (`main` branch):** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev (`develop` branch):** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **Specific PR branch to Dev:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>`

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated RCA (Root Cause Analysis) loop:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Diskless Alpine Persistence

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. This ensures configuration survives diskless reboots.

### Known Gotchas & Fixes

- **`pkill -f` self-termination:** Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Fix: pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **`scp -r` on `.git/objects`:** Read-only `0444` files cause exit code `1`/`255`. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **Caddy `{uri}` in Ansible `-a` strings:** Jinja2 template syntax errors. Fix: use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format:** Output is unquoted bracketed items, not valid JSON. Fix: strip brackets, split on comma, write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **OpenRC `HOME` unset:** Background processes fail with exit `255`. Fix: store deploy keys on persistent mount and pass `-o StrictHostKeyChecking=no`.

### Pre-Flight Checklist

1. Verify `ansible_connection` is `ssh` (not `local`) in inventory and `host_vars`.
2. Run `ansible -i inventory.ini <group> -m ping` before any new playbook.
3. Confirm no stale `host_vars` overrides exist.
4. Check port availability with `ss -tulpn` on target.
5. Validate container images support `linux/arm64` for Pi targets.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:31 PM EST.*
