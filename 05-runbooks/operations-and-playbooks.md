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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless, `apkovl` overlay |
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, no target role |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is reserved by an existing `python3` service. Use `8088` for sandbox staging. Always check `ss -tulpn` before assigning new ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` using `ansible.builtin.uri`.

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace | Ingress |
|---|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` | `kanban.home` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` | `kanban-dev.home` |

Deploy commands from `~/homelab-iac`:

- **Prod:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **Specific PR branch:** add `-e git_branch=fix/<branch>`

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a staging node, always ping first:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and correct `ansible_connection` resolution before any destructive tasks execute.

### Diskless Alpine OpenRC Daemon Patterns

Interactive SSH as `maynard` works, but OpenRC background processes fail with `exit status 255` when `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

### Safe File Sync Over SSH

Copying git-initialized directories via `scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Use tar streaming instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>
```

### Process Management Without Self-Termination

`pkill -f` over SSH can kill its own shell when the command string matches the pattern. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`, launches `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`, and sleeps `0.6s` so the port is bound before returning.

### Caddy & Ansible Template Conflicts

Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: tasks hitting `3/3 ESCALATED` trigger classification, snapshot freezing under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`, branch creation (`fix/<rca-id>`), `pytest -v` validation, live Dev replay on `:8089`, and GitHub PR creation via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Pi-hole DNS Hosts Format

Pi-hole v6 `dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as source of truth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing systems through declarative config files |
| **RCA** | Root Cause Analysis — automated diagnosis of failed tasks |
| **R

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:18 PM EST.*
