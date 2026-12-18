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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over this key with passwordless `sudo` active.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `ansible.builtin.service` |
| `infra-pi-01` (`.home`) | Alpine/OpenRC | Diskless, `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services — `systemd` modules will not work. On `sandbox-pi`, avoid port `8080` (already occupied by a `python3` service); use `8088` or higher for sandbox staging.

### Docker Module

Always use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist. Port mappings follow `HOST:CONTAINER` order.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | `infra-pi-01.home:8088` |
| `-e target_env=dev` | `infra-pi-01.home:8089` |
| `-e target_env=dev -e git_branch=fix/<br>` | Dev with PR branch |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` services and workspace `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, replays the frozen snapshot on Dev (`:8089`), and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new or modified node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: `ss -tulpn` on the target to verify no port conflicts.
3. **Host vars audit**: Check for stale `host_vars/` overrides that could redirect execution to `localhost`.
4. **Known hosts**: If a node's IP changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Common Deployment Patterns

**File transfer to diskless nodes**: Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead of `scp -r`, which fails on read-only `.git/objects/*` files (`0444` permissions).

**Remote process management**: Avoid `pkill -f` over SSH (self-termination risk). Instead, pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`, launches `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`, and sleeps `0.6s` to confirm port binding.

**Caddy redirects in Ansible**: Never pass `{uri}` inside `ansible -m shell -a` strings — Jinja2 will interpret it as template syntax. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

**Pi-hole v6 DNS hosts**: `pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as source of truth.

**Manual project porting (Prod → Dev)**:
`ssh maynard@infra-pi-01.home "python3 /mnt/telemetry-data/kanban-dev/import_project_from_prod.py <PROJECT_ID>"`

### Headless Daemon Prerequisite

Before automated pipelines can function, save LLM settings in **⚙️ Settings** at least once so `/mnt/telemetry-data/kanban/config.json` exists on disk, then toggle **🤖 Daemon: ON** to set `runner_active: true` in `.board_state.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative, version-controlled files |
| **PR** | Pull

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:01 AM EST.*
