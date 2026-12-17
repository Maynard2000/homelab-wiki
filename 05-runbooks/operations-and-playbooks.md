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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to execute locally on `ai-master` instead of reaching `sandbox-pi` (`192.168.1.99`).

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images; avoid port `8080` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | `apk` + `community.general.apk`; no `systemd` |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless; `apkovl` overlay on `pihole.home` |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.
- Caddy `{uri}` inside Ansible `-a` shell strings triggers Jinja2 errors — use `ansible.builtin.blockinfile` or `ansible -m script` instead.

### EE-Kanban Dual-Instance CI/CD

The `deploy-ee-kanban.yml` playbook supports environment targeting:

```bash
# Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Prod runs on `infra-pi-01.home:8088`, Dev on `infra-pi-01.home:8089`. Both use OpenRC services with workspaces under `/mnt/telemetry-data/`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Ports & Ingress

| Service | Port | Ingress Route |
|---|---|---|
| EE-Kanban Prod | `8088` | `kanban.home` → HTTPS |
| EE-Kanban Dev | `8089` | `kanban-dev.home` → HTTPS |
| EE-Kanban Staging | `8095` | `sandbox.home` (SSH prototype) |

### OpenRC Daemon Patterns (Alpine)

Diskless Alpine nodes lack `systemd`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted via `apkovl` overlays. Background processes require explicit `HOME` and writable `known_hosts` — store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`).

### Self-Healing PR Pipeline

1. Task hits `3/3 ESCALATED` → `worker.py` classifies as `harness` bug.
2. `replay_gate.snapshot_project_for_rca()` freezes project state.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches, runs `pytest -v`.
4. Syncs to Dev (`:8089`), restarts services, replays frozen snapshot.
5. Opens PR via `GITHUB_TOKEN`; human reviews and merges to `main`.

### File Transfer Gotchas

- `scp -r` fails on read-only `.git/objects/*` (`0444`). Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- `pkill -f` in remote SSH commands can self-terminate. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

### Pre-Flight Checklist

1. `ansible -i inventory.ini <group> -m ping` — confirm SSH reachability.
2. Verify no stale `host_vars` overrides exist.
3. Confirm `ansible_connection: ssh` in both `hosts.yml` and group vars.
4. Check port availability with `ss -tulpn` on target.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **OpenRC** | Alpine Linux's init system (alternative to `systemd`) |
| **RCA** | Root Cause Analysis — automated diagnosis of failed tasks |
| **`apkovl`** | Alpine Package Overlay — a tarball persisting filesystem changes on diskless Alpine |
| **`host_vars`** | Per-host variable files in Ansible that override group/inventory defaults |
| **`delegate_to`** | Ansible directive to run a task on a different host than the target |
| **Flux-Resilient Standard** | Rule: never hardcode mutable hardware facts in configs |
| **Scout & Surgeon** | 3-tier AST editing pipeline: map → scout → draft → approve |
| **`known_hosts`** | SSH

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:45 PM EST.*
