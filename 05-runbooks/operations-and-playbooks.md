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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to execute locally on `ai-master` instead of reaching the intended target.

SSH keys use the dedicated homelab identity at `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are configured on all managed nodes. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Verify `linux/arm64` images; avoid port `8080` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | `apk` + `community.general.apk`; no `systemd` |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless; `apkovl` overlay on `pihole.home` |

### Docker Module Usage

Always use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist. Docker port mappings follow `HOST:CONTAINER` syntax. Before assigning sandbox ports, check `ss -tulpn` on the target to avoid conflicts.

### Alpine Diskless Persistence

On `infra-pi-01`, OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. This overlay survives reboots on the diskless node.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01`:

| Plane | Port | Services | Ingress |
|---|---|---|---|
| Prod | `8088` | `ee-kanban` + worker | `kanban.home` |
| Dev | `8089` | `ee-kanban-dev` + worker | `kanban-dev.home` |

Deployment commands from `~/homelab-iac`:

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Deployment Prerequisites

- Save LLM settings in **⚙️ Settings** at least once so `/mnt/telemetry-data/kanban/config.json` exists on disk.
- Toggle **🤖 Daemon: ON** in the top bar to set `runner_active: true` in `.board_state.json`.

### Self-Healing PR Pipeline

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness`. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge**: Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, and deploy `target_env=prod`.

### Common Deployment Gotchas

- **`scp -r` on git repos**: Overwrites read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote command strings matching the pattern kill the SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Verification Pattern

Always run a connectivity check before executing new playbooks:

```bash
ansible -i inventory.ini <target-group> -m ping
```

For HTTP endpoint verification, delegate to `localhost` (`ai-master`) using `delegate_to: localhost` with `ansible.builtin.uri` to confirm end-to-end LAN reachability.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of a defect or failure |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant context from a knowledge base |
| **TL

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:30 AM EST.*
