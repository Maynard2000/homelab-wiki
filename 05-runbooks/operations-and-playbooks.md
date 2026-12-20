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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/` override file once silently forced playbooks to execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC) | `apk` + `community.general.apk` |
| `infra-pi-01` (`.home`) | Alpine (OpenRC) | Diskless; `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` (not `systemd`). Docker modules must use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is reserved by an existing `python3` service. Use `8088` for sandbox staging. Always run `ss -tulpn` before assigning new ports. The EE-Kanban deployment uses:

| Service | Port | Plane |
|---|---|---|
| `ee-kanban` | `8088` | Prod |
| `ee-kanban-dev` | `8089` | Dev |
| Sandbox staging | `8095` | Prototype |

## Deployment & Wiring

### EE-Kanban Deployment Commands

From `~/homelab-iac`:

- **Prod (`main`):** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev (`develop`):** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **Specific PR branch:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>`

### Diskless Alpine Persistence

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. This overlay survives reboots on diskless nodes. Background processes require `HOME` to be set and `known_hosts` writable — store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`).

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated RCA loop:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Test** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the task reaches `Done`.
4. **PR & Merge** — Opens a GitHub PR via `GITHUB_TOKEN` (mode `0600`). Human reviews, merges to `main`, then deploys `target_env=prod`.

### Common Gotchas & Fixes

- **`scp -r` on git repos:** Overwrites read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination:** The remote command string matches its own pattern. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings:** Triggers Jinja2 template errors. Use `ansible -m script` or `blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format:** Output is unquoted bracketed text, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Pre-Flight Checklist

Before running any new playbook against a target:

1. Verify `ansible_connection` is `ssh` (check both `hosts.yml` and any `host_vars/` overrides).
2. Ping the target: `ansible -i inventory.ini <group> -m ping`.
3. Confirm port availability with `ss -tulpn` on the target.
4. Validate HTTP endpoints from `ai-master` via `delegate_to: localhost`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before applying a fix |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative, version-controlled files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:30 PM EST.*
