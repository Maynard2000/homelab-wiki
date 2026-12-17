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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override with `ansible_connection: local` once caused playbooks to silently execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` with passwordless `sudo` configured on all managed nodes.

### Node Inventory

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, ARM64 |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container sandbox |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | DNS + apkovl persistence |

### Platform-Specific Modules

Different operating systems require different Ansible modules:

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` is available.
- **Docker containers**: Always use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.
- **ARM64 nodes** (`sandbox-pi`): Always verify container images support `linux/arm64` before deployment.

### Port Assignments

| Port | Service / Node |
|---|---|
| `8080` | Reserved on `sandbox-pi` (python3) |
| `8088` | EE-Kanban prod (`infra-pi-01`) |
| `8089` | EE-Kanban dev (`infra-pi-01`) |
| `8095` | SSH prototype staging (`sandbox`) |

Always run `ss -tulpn` before assigning sandbox ports to avoid conflicts.

## Deployment & Wiring

### Running Playbooks

Standard execution pattern from `ai-master`:

```bash
ansible-playbook -i inventory.ini <playbook>.yml
```

For EE-Kanban specifically:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Verification

Before running any new playbook against a target, always verify connectivity:

```bash
ansible -i <inventory_path> <group> -m ping
```

This catches stale `host_vars`, SSH key issues, and connection misconfigurations before they cause silent failures.

### EE-Kanban CI/CD Pipeline

The self-healing pipeline operates across two planes on `infra-pi-01.home`:

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Test**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **PR & Merge**: Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys prod.

### Persistence on Diskless Alpine

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` to survive reboots on diskless nodes.

### Known Gotchas

- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 template errors. Use `ansible -m script` or `blockinfile` instead.
- **`scp -r` on git-initialized dirs**: Fails on read-only `.git/objects/*`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: The remote command string matches its own pattern. Filter with `int(p) != os.getpid()` and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on commas, write back as a proper JSON array.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | Open-source automation tool that configures remote nodes over SSH using YAML playbooks — no agent required on targets. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used by Scout & Surgeon to understand and safely edit code. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick; its count/size is mutable hardware state. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation; model varies across nodes. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **Jinja2** | Python templating engine used by Ansible; `{uri}` in shell strings conflicts with

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:25 PM EST.*
