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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. Stale `host_vars` files can silently override `hosts.yml` and cause playbooks to execute on `ai-master` instead of the intended target.

| Node | Role / OS | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ubuntu | Local (control) |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, staging | SSH, `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | SSH, `apk` + busybox |
| `infra-pi-01.home` (`:8088`) | EE-Kanban prod | SSH, OpenRC |

### SSH Key Management

All nodes authenticate via `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Module Gotchas

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Docker port mappings follow `HOST:CONTAINER` order.
- On Alpine (`appliance-pi`), use `community.general.apk` and `ansible.builtin.service` (OpenRC, no systemd).
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` for staging.

### Pre-Flight Verification

Always ping before running playbooks:

```bash
ansible -i inventory.ini sandbox -m ping
```

Check port availability with `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a single playbook with environment targeting:

| Command | Target |
|---|---|
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod` | Prod (`:8088`) |
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev` | Dev (`:8089`) |
| `... -e git_branch=fix/<branch>` | Specific PR to Dev |

**Prod plane** runs OpenRC services `ee-kanban` + `ee-kanban-worker` on `infra-pi-01.home:8088`, workspace `/mnt/telemetry-data/kanban`. **Dev plane** runs `ee-kanban-dev` + `ee-kanban-dev-worker` on `:8089`, workspace `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

1. Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the task reaches `Done`.
5. Opens a PR via `GITHUB_TOKEN` (`/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews and merges to `main`, then deploys `target_env=prod`.

### Diskless Alpine Deployment Gotchas

- **OpenRC `HOME` unset**: Store deploy keys on persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` overwrites read-only `.git/objects`**: Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`, launches `subprocess.Popen(..., start_new_session=True)`, and sleeps `0.6s` before returning.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 errors. Use `ansible -m script` or `blockinfile` instead.

### Manual Project Porting (Prod → Dev)

```bash
ssh maynard@infra-pi-01.home \
  "python3 /mnt/telemetry-data/kanban-dev/import_project_from_prod.py <PROJECT_ID>"
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces systemd). |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure before applying a fix. |
| **`apkovl`** | Alpine Package Overlay — a tarball that persists custom packages and configuration on diskless Alpine installations. |
| **`host_vars

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:00 AM EST.*
