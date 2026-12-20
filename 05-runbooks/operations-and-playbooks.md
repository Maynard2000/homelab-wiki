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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `ansible.builtin.service` |
| `infra-pi-01` (`home:8088`) | Alpine/OpenRC | Diskless; `apkovl` persistence |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management — there is no `systemd`. On `sandbox-pi`, avoid port `8080` (already bound by a `python3` service); use `8088` or higher for staging containers. Always check `ss -tulpn` before assigning ports.

### Module Gotchas

- `ansible.builtin.docker_container` is **invalid** — use `community.docker.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors — use `ansible -m script` or `blockinfile` instead.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01`:

| Plane | Port | Ingress |
|---|---|---|
| Prod (`main`) | `8088` | `kanban.home` |
| Dev (`develop`) | `8089` | `kanban-dev.home` |

Deploy commands from `~/homelab-iac`:

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

The automated RCA loop operates in four stages:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Diskless Alpine Pitfalls

When deploying to diskless Alpine nodes, OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

For file transfers, avoid `scp -r` on git-initialized directories (read-only `.git/objects` cause failures). Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.

### Pre-Flight Checklist

Before running any new playbook against a staging node:

1. Verify inventory: `ansible -i <inventory> <group> -m ping`
2. Confirm `ansible_connection: ssh` (no `host_vars` overrides)
3. Check port availability: `ss -tulpn` on target
4. Validate container image architecture matches target (`linux/arm64` for Pis)
5. Delegate HTTP verification to `localhost` (`ai-master`) via `delegate_to: localhost`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before applying a fix |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **OpenRC** | A lightweight init system used by Alpine Linux (alternative to `systemd`) |
| **`apkovl`** | Alpine Package Overlay — a tarball that persists custom packages and configs on diskless Alpine installations |
| **`apkovl.tar.gz`** | The compressed overlay file stored on a persistent node (e.g., `pihole.home`) to survive

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:21 AM EST.*
