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
| `infra-pi-01` (`home:8088`) | Alpine/OpenRC | Diskless, `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management — there is no `systemd`. On `sandbox-pi`, avoid port `8080` (already bound by a `python3` service); use `8088` or higher. Always check `ss -tulpn` before assigning sandbox ports.

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors — use `ansible -m script` or `blockinfile` instead.
- Pi-hole v6 `dns.hosts` output is unquoted bracketed text, not valid JSON — strip brackets, split on commas, and write back via `pihole-FTL --config`.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban service runs two planes on `infra-pi-01`:

| Plane | Port | Workspace | Ingress |
|---|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` | `kanban.home` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` | `kanban-dev.home` |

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

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`, all committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes the project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, syncs to the Dev plane on `:8089`, replays the frozen snapshot, and opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human review and merge to `main` completes the loop.

### Diskless Alpine Daemon Patterns

On diskless Alpine nodes, OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`. When copying git-initialized directories, stream via `tar --exclude=.git` piped over SSH rather than `scp -r`, which fails on read-only `.git/objects/*` files.

### Pre-Flight Checklist

1. Verify SSH connectivity: `ansible -i inventory.ini <group> -m ping`
2. Confirm `ansible_connection: ssh` in both `hosts.yml` and any `host_vars` files.
3. Check port availability on target: `ss -tulpn`
4. Validate container image architecture matches target (ARM64 vs x86).
5. Run playbook in check mode (`--check`) before live execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before applying a fix |
| **RAG** | Retrieval-Augmented Generation — augmenting an LLM's context with relevant documents before generating a response |
| **TLA** | Three-Letter Acronym — any abbreviation made of initial letters (e.g., DNS, SSH) |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd |
| **apkovl** | Alpine Package Overlay — a tarball that persists custom packages and configs on diskless Alpine installs |
| **hub-and-spoke

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:48 PM EST.*
