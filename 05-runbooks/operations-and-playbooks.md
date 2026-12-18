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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to silently execute on `ai-master` instead of the intended target.

**Verified connection targets:**

| Host | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine/OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. Always verify connectivity with `ansible -i <inventory> <group> -m ping` before running playbooks.

### Module Selection

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Use `community.general.apk` for Alpine package management.
- Use `ansible.builtin.service` for OpenRC service control on Alpine nodes.
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it.

### Profile Infrastructure

`profile_infra.yaml` is parsed by `_wiki_planner.py` to generate per-node wiki pages. It declares node hostnames and metadata under a `nodes` key (dict or list format). The planner iterates nodes, sanitizes hostnames, and generates documentation stubs — keeping wiki content in sync with declared infrastructure.

## Deployment & Wiring

### EE-Kanban Deployment

The EE-Kanban service runs dual instances on `infra-pi-01.home` using OpenRC daemons:

| Instance | Port | Workspace |
|---|---|---|
| Prod (`ee-kanban`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`ee-kanban-dev`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

**Deploy commands:**

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific fix branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via Alpine `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` survive reboots through this mechanism.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the file, runs `pytest -v`.
3. Patched code syncs to Dev (`:8089`), restarts services via scoped sudoers, replays the frozen snapshot, and verifies the task reaches `Done`.
4. A PR opens on GitHub using `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Known Gotchas

- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with exit 255. Store deploy keys on persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures on re-deploy. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote command strings match their own process. Filter by PID (`int(p) != os.getpid()`) and use `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 conflicts. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed syntax, not valid JSON. Strip brackets, split on commas, write back as JSON array.

### Pre-Flight Checklist

1. Verify SSH: `ssh maynard@<target> echo ok`
2. Ping via Ansible: `ansible -i inventory.ini <group> -m ping`
3. Check port availability: `ss -tulpn` on target
4. Confirm no stale `host_vars` overrides exist in inventory directories
5. Validate `ansible_connection: ssh` in both `hosts.yml` and any `host_vars` files

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **NIC** | Network Interface Card — physical or virtual network adapter |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces systemd) |
| **PR** | Pull Request — proposed code change awaiting review/merge |
| **RCA** | Root Cause Analysis — systematic investigation of a failure's

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:31 AM EST.*
