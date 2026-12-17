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

**Verified node connections:**

| Node | Role / OS | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ubuntu | Local (control) |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, staging | SSH, `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | SSH, `id_ed25519_homelab` |

SSH keys are stored at `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. Always verify connectivity before running playbooks:

```bash
ansible -i inventory.ini sandbox -m ping
```

### Module Selection

- **Alpine Linux nodes** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` is available.
- **Docker containers**: Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which does not exist). Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification**: Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability from the control node.

### Port Discipline

Port `8080` on `sandbox-pi` (`192.168.1.99`) is reserved by an existing `python3` service. Always run `ss -tulpn` before assigning sandbox ports. The staging convention uses `8088` for production services and `8089` for dev instances.

### Jinja2 & Shell String Pitfalls

Passing Caddy `{uri}` variables inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs on diskless Alpine (`infra-pi-01.home`) with two planes:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

**Deploy commands:**

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for diskless boot survival.

### Diskless Alpine Daemon Patterns

Interactive SSH as `maynard` works, but OpenRC background processes fail with `exit status 255` because `HOME` is unset or `/.ssh/known_hosts` is not writable. Deploy keys are stored on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) with explicit `StrictHostKeyChecking` options.

### Safe File Sync Over SSH

`scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). The verified pattern streams files via tar:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: tasks hitting `3/3 ESCALATED` trigger snapshot freezing, branch creation (`fix/<rca-id>`), pytest validation, live Dev replay on port `8089`, and GitHub PR creation via `GITHUB_TOKEN`. Human review and merge to `main` completes the cycle.

### Known Host Recovery

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes |
| **CICD** | Same as CI/CD |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick installed in a motherboard |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **NIC** | Network Interface Card — the hardware (or virtual) network adapter; named `enp9s0`, `eth0`, etc. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo; replaces `systemd` on lightweight distros |
| **PR** | Pull Request — a proposal to merge code changes, reviewed before integration |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred and fixing it |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:38 AM EST.*
