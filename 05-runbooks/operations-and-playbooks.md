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
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC, no systemd |
| `infra-pi-01` (`home:8088`) | Prod | Diskless Alpine, EE-Kanban |

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Platform-Specific Modules

Different nodes require different Ansible modules:

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` is available.
- **ARM64 Raspberry Pi** (`sandbox-pi`): Always verify container images support `linux/arm64` before deploying. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which is invalid).
- **Docker port mappings**: Always specify `HOST:CONTAINER` order. Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088:80` instead.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `infra-pi-01.home:8088` |
| `-e target_env=dev` | Dev on `infra-pi-01.home:8089` |
| `-e git_branch=fix/<branch>` | Specific PR branch to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` + `ee-kanban-worker` for prod; `ee-kanban-dev` + `ee-kanban-dev-worker` for dev). Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a staging node, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Check port availability on target nodes with `ss -tulpn` before assigning new service ports. Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` in playbooks.

### Known Deployment Gotchas

1. **Caddy `{uri}` in Ansible shell strings**: Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
2. **Pi-hole v6 `dns.hosts` format**: `pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as source of truth.
3. **Diskless Alpine SSH daemons**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `-o StrictHostKeyChecking` options.
4. **`scp -r` on git-initialized directories**: Subsequent deploys fail on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
5. **`pkill -f` self-termination**: Remote `pkill -f` can match its own SSH shell. Pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated self-healing loop: tasks hitting `3/3 ESCALATED` trigger RCA classification. For harness bugs, the project state is frozen under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`, a `fix/<rca-id>` branch is created, patched, unit-tested with `pytest -v`, replayed against the live Dev instance on `:8089`, and a PR is opened via `GITHUB_TOKEN`. Human review and merge to `main` completes the cycle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **LLM** | Large Language Model — AI model used for automated code analysis and root-cause classification |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **PR** | Pull Request — a request to merge code changes into the main branch after review |
| **RCA** | Root Cause Analysis — the process of identifying the underlying

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:08 PM EST.*
