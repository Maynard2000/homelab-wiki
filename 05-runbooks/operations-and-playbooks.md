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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced `ansible_connection: local`, causing playbooks to execute on `ai-master` instead of the intended target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, SSH key source |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC, `apk` |
| `infra-pi-01.home` | Prod/Dev | EE-Kanban, diskless Alpine |

SSH authentication uses the key `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are verified on all edge nodes before playbook execution. Always run `ansible -i inventory.ini <group> -m ping` as a pre-flight check before running new playbooks.

### Module Selection

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`) for container management.
- Use `community.general.apk` for Alpine package installs.
- Use `ansible.builtin.service` for OpenRC service management on Alpine nodes.
- Docker port mappings follow `HOST:CONTAINER` order. Check `ss -tulpn` before assigning ports — port `8080` is occupied on `sandbox-pi`.

### `profile_infra.yaml`

This file declares roles and intended services per node. It is consumed by tooling like `_wiki_planner.py` to generate node-specific documentation. It must never contain hardware-specific mutable state.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` + `ee-kanban-dev-worker` at `/mnt/telemetry-data/kanban-dev`. Persistence is achieved by committing OpenRC scripts and config into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies the bug as `project` vs `harness`. For harness bugs, the pipeline snapshots the project state, checks out a `fix/<rca-id>` branch, patches the modular file, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR. Human review and merge to `main` triggers prod deployment.

### Operational Gotchas

- **Diskless Alpine `HOME`**: OpenRC background processes fail with exit `255` if `HOME` is unset. Store deploy keys on the persistent mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git` dirs**: Read-only `.git/objects/*` files cause `scp` failures on redeploy. Stream via `tar --exclude=.git` piped over SSH instead.
- **`pkill -f` self-termination**: Remote `pkill -f` can match its own SSH shell. Use a Python snippet that filters `os.getpid()` and launches via `subprocess.Popen(start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 template syntax conflicts with Caddy's `{uri}`. Use `ansible.builtin.blockinfile` or `ansible -m script` instead of inline shell strings.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config`.

### Known Hosts Management

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`). |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant document retrieval. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., IaC, CI/CD). |
| **`apkovl`** | Alpine Package Overlay — a tarball preserving Alpine Linux customizations across diskless boots. |
| **`host_vars`** | Ansible variable files scoped to a specific host; override group and play-level vars. |
| **Hub-and-spoke** | Architecture where one central node (hub) manages and pushes config to distributed nodes (spokes). |
| **Flux-Resilient Standard** | Design principle: never hardcode mutable hardware state in configs or

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:25 AM EST.*
