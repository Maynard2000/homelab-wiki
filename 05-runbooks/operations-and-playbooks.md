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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01` (`home:8088`) | Diskless Alpine | OpenRC, `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management — there is no `systemd`. On `sandbox-pi`, avoid port `8080` (already bound by a `python3` service); use `8088` for staging. Docker modules must use `community.docker.docker_container`, not `ansible.builtin.docker_container`.

### EE-Kanban Dual-Instance Architecture

The EE-Kanban deployment runs two planes on `infra-pi-01`:

| Plane | Port | Services |
|---|---|---|
| Prod | `8088` | `ee-kanban` + worker |
| Dev | `8089` | `ee-kanban-dev` + worker |

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`, all committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Running Playbooks

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
2. **Port verification**: Run `ss -tulpn` on the target to confirm port availability before assigning container mappings.
3. **HTTP validation**: Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

### Known Gotchas & Fixes

- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur when passing `redir https://...{uri}` inline. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **`scp -r` on git-initialized dirs**: Read-only `.git/objects/*` files cause exit code `1`/`255`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill -f` matches its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: tasks hitting `3/3 ESCALATED` trigger snapshot freezing under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline checks out `fix/<rca-id>`, patches modular files, runs `pytest -v`, replays against the Dev instance on `:8089`, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic analysis and editing |
| **RCA** | Root Cause Analysis — the process of identifying why a task failed before applying a fix |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated build, test, and deploy pipelines |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **`apkovl`** | Alpine Package Overlay — a tarball preserving packages and config across diskless Alpine reboots |
| **Flux-Resilient Standard** | The rule that mutable hardware state must never be hardcoded in configs or playbooks |
| **Scout & Surgeon** | A 3-tier AST editing pipeline: scout targets, draft edits, stage diffs for approval |
| **`apkovl.tar.gz`** | The persistent overlay archive committed to `pihole.home` to survive diskless node reboots |
| **`host_vars`** | Per-host variable files in Ansible that override group-level settings (precedence gotcha) |
| **`delegate_to`** | An Ansible directive that runs a task on a different host than the current play target |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:13 AM EST.*
