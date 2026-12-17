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
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, LLM runner |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Module Gotchas

- Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.
- Docker port mappings follow `HOST:CONTAINER` order.
- On Alpine (`appliance-pi`), use `community.general.apk` and `ansible.builtin.service` (OpenRC, no systemd).
- Always verify container images support `linux/arm64` before deploying to Raspberry Pi nodes.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` instead.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<br>` | PR branch → Dev |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) with workers, backed by `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev` respectively. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — always run before any playbook.
2. **Port audit**: `ss -tulpn` on target to confirm no conflicts.
3. **HTTP verification**: Delegate checks to `localhost` (`ai-master`) via `delegate_to: localhost` to verify end-to-end LAN reachability.

### Known Deployment Pitfalls

- **`scp -r` on git repos**: Overwrites read-only `.git/objects/*` files. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill` matches its own SSH command string. Fix: pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 template errors. Fix: use `ansible.builtin.blockinfile` or `ansible -m script` instead of inline shell strings.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed text, not valid JSON. Fix: strip brackets, split on commas, write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` patches and runs `pytest -v`, then replays against the live Dev instance (`:8089`). A PR is opened on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). After human review and merge to `main`, deploy with `target_env=prod`.

### Operational Runbook Location

Runbooks are stored under `~/homelab-iac/docs/` and indexed by `_wiki_planner.py`. The planner watches `docs/` for changes and auto-generates per-node runbook stubs from `profile_infra.yaml` node definitions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **LLM** | Large Language Model — AI model used for automated code analysis and root-cause classification. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces systemd). |
| **PR** | Pull Request — a request to merge code changes, reviewed before integration. |
| **RCA** | Root Cause Analysis — systematic process of identifying the origin of a fault. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., IaC, CI/CD). |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used in Ansible inventories. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:00 PM EST.*
