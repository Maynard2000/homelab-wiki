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

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are provisioned on sandbox nodes. Always verify connectivity with `ansible -i inventory.ini <group> -m ping` before running playbooks.

### Module Gotchas

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- On Alpine nodes, use `community.general.apk` and `ansible.builtin.service` (OpenRC, no systemd).
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### Flux-Resilient Hardware Standard

Never hardcode mutable hardware identifiers in playbooks or `profile_infra.yaml`. This includes RAM size, DIMM counts, GPU model, `/dev/sd*` or `/dev/nvme*` paths, and NIC names. Keep `profile_infra.yaml` declarative for roles and intended services only.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

**Deploy commands:**

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC services (`ee-kanban`, `ee-kanban-worker`, `ee-kanban-dev`, `ee-kanban-dev-worker`) are persisted in `infra-pi-01.apkovl.tar.gz` on `pihole.home`. Ingress routes `kanban.home` and `kanban-dev.home` through Caddy to `https://maynard-homelab.dev`.

### Self-Healing PR Pipeline

1. **Escalation**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot & Branch**: `replay_gate.snapshot_project_for_rca()` freezes state; `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches, and runs `pytest -v`.
3. **Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads frozen snapshot, verifies fix.
4. **PR & Merge**: Opens GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys prod.

### Diskless Alpine Pitfalls

- **OpenRC `HOME` unset**: Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote command string matches its own process. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 conflicts. Use `ansible.builtin.blockinfile` or `ansible -m script` instead.

### SSH Key Rotation

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **NIC** | Network Interface Controller — hardware (or virtual) network adapter; names like `enp9s0` are mutable. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces systemd). |
| **PR** | Pull Request — a request to merge code changes into the main branch, triggering review and CI. |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure to produce a targeted fix. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant document

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:51 AM EST.*
