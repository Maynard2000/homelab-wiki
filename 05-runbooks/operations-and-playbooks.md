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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file can silently override `hosts.yml` and cause playbooks to execute on `ai-master` instead of the intended target.

SSH key used across the cluster: `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node Profiles

| Node | OS / Notes |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container testing |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC, busybox |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | DNS + `apkovl` persistence |

### Module Gotchas

- Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, port `8080` is occupied by a `python3` service; use `8088` or higher.
- On Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services.

### EE-Kanban Deployment

The `deploy-ee-kanban.yml` playbook supports dual-instance deployment via extra vars:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific fix branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Prod runs on `infra-pi-01.home:8088` with workspace `/mnt/telemetry-data/kanban`. Dev runs on `infra-pi-01.home:8089` with workspace `/mnt/telemetry-data/kanban-dev`. Both use OpenRC services (`ee-kanban` / `ee-kanban-dev`) and persist their state via `apkovl` overlays committed on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test** — always verify connectivity before running playbooks:
   ```bash
   ansible -i inventory.ini sandbox -m ping
   ```
2. **Port audit** — run `ss -tulpn` on the target to confirm the desired port is free.
3. **Host key rotation** — if a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Known Deployment Pitfalls

| Issue | Fix |
|---|---|
| `scp -r` fails on `.git/objects` | Stream via `tar --exclude=.git` |
| `pkill -f` kills own SSH shell | Filter by PID, use `start_new_session=True` |
| Caddy `{uri}` in `-a` strings | Use `ansible -m script` or `blockinfile` |
| Pi-hole v6 `dns.hosts` parse fail | Strip brackets, split on comma, rewrite JSON |

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated RCA (Root Cause Analysis) loop. When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure. For harness bugs, it snapshots the project state, checks out a `fix/<rca-id>` branch, patches the relevant module, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR. Human review and merge to `main` triggers a prod deploy.

### Scout & Surgeon Workflow

For code or UI edits in `lab-runner` or `homelab-iac`, invoke `scout_and_surgery(repo="...", task="<spec>")`. The pipeline maps contracts on `orin-nano`, scouts on `z170n`, drafts on `agx-orin`, and presents a unified diff for human approval (`Approve & Apply Patch`) before any file is modified on disk.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **RCA** | Root Cause Analysis — automated classification and patching of failures |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled definitions |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **`apkovl`** | Alpine Package Overlay — a tarball preserving packages and config across diskless boots |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes config to many edge nodes (spokes) |
| **Flux-Resilient Standard** | Rule that mutable hardware facts are never hardcoded; only roles and services are declared |
| **`host_vars`** | Per-host variable files in Ansible that override group-level settings |
| **`delegate_to`** | Ansible directive to run a task on a different host than the current target |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:45 PM EST.*
