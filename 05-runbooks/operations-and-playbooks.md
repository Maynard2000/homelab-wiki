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
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, SSH keys |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01` (`home:8088`) | Prod | EE-Kanban, diskless |

SSH key used across the cluster: `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. Always verify connectivity with `ansible -i <inventory> <group> -m ping` before running new playbooks.

### Docker & Port Conventions

When deploying containers via Ansible, use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax. Port `8080` is reserved on `sandbox-pi` — use `8088` or higher for staging. Check `ss -tulpn` before assigning ports. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost`.

### Alpine Linux Targets

Alpine nodes (`appliance-pi`, `infra-pi-01`) use `apk` + OpenRC — no `systemd`, busybox userland. Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Diskless Alpine nodes persist state via `apkovl` overlays committed to `pihole.home`.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod (`:8088`, `main` branch) |
| `-e target_env=dev` | Dev (`:8089`, `develop`) |
| `-e git_branch=fix/<br>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` services and workspace `/mnt/telemetry-data/kanban-dev`. Ingress routes `kanban.home` and `kanban-dev.home` through Caddy to `https://maynard-homelab.dev`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs, the system snapshots project state, checks out a `fix/<rca-id>` branch, patches the modular file, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR for human review. The `GITHUB_TOKEN` is stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

## Deployment & Wiring

### Known Hosts & SSH Troubleshooting

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Common Deployment Gotchas

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill` can kill its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on commas, write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Operational Runbook Structure

Runbooks are organized under `docs/` in the IaC repo and tracked by the wiki planner (`_wiki_planner.py`). The planner watches `docs/` for changes and auto-generates wiki pages from markdown files including `future-projects.md`, `deploy-ee-kanban.md`, and `ee-kanban-cicd.md`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CICD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **RCA** | Root Cause Analysis — systematic investigation into why a failure occurred |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant document context |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like AST, CI/CD, IaC |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — a tarball preserving persistent state on diskless Alpine nodes |
| **hub-and-spoke** | Architecture where one central node (hub) controls and pushes config to many edge nodes (spokes) |
| **Flux-Resilient** | Design principle: never hardcode mutable hardware facts

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:45 AM EST.*
