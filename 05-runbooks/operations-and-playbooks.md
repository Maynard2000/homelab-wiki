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

**Verified connection targets:**

| Host | IP | OS / Notes |
|---|---|---|
| `ai-master` | `192.168.1.102` | Control node, SSH key source |
| `sandbox-pi` | `192.168.1.99` | ARM64 Pi, Docker host |
| `appliance-pi` | `192.168.1.167` | Alpine, OpenRC, no systemd |
| `infra-pi-01.home` | — | Alpine diskless, EE-Kanban |

SSH authentication uses the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH with passwordless `sudo` enabled.

### Module Selection by Platform

Different nodes require different Ansible modules:

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` is available.
- **Docker containers** (`sandbox-pi`): Use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist. Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification**: Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability from the control node.

### Reserved Ports & Pre-Flight Checks

Always run `ss -tulpn` before assigning sandbox ports. Port `8080` on `sandbox-pi` is occupied by a `python3` service. Use `8088` for sandbox staging instead.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment targeting via extra vars:

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

**Prod plane** runs on `infra-pi-01.home:8088` with OpenRC services `ee-kanban` + `ee-kanban-worker`, workspace at `/mnt/telemetry-data/kanban`. **Dev plane** runs on `infra-pi-01.home:8089` with `ee-kanban-dev` + `ee-kanban-dev-worker`, workspace at `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Validation Pattern

Before running any new playbook against a target, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and correct `ansible_connection` resolution before any destructive tasks execute.

### Known Hosts & Key Rotation

If a node's IP changes or SSH fingerprints mismatch, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Diskless Alpine Daemon Environment

OpenRC background processes on diskless Alpine nodes fail with `exit status 255` when `HOME` is unset or `/.ssh/known_hosts` is not writable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

### Safe File Sync Pattern

Copying git-initialized project directories via `scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Use the streaming pattern instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: tasks hitting `3/3 ESCALATED` trigger snapshot freezing under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, replays against the Dev instance on `:8089`, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Jinja2 & Shell String Pitfalls

Passing Caddy redirect syntax (`{uri}`) inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing curly-brace variables.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **RCA** | Root Cause Analysis — automated investigation of failures to identify and patch the underlying bug |
| **RAG** | Retrieval-Augmented Generation — augmenting AI responses with relevant documents from a knowledge base |
| **OpenRC** | A service manager used by Alpine Linux and other non-systemd distributions

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:30 PM EST.*
