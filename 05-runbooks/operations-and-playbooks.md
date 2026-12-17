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
| `infra-pi-01` | `pihole.home` | Alpine diskless, EE-Kanban prod |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are active on all managed nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Module Selection

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Use `community.general.apk` for Alpine package management.
- Use `ansible.builtin.service` for OpenRC service control on Alpine nodes.
- Docker port mappings follow `HOST:CONTAINER` syntax.

### Port Reservations

Avoid port `8080` on `sandbox-pi` (`192.168.1.99`) — a `python3` service already binds `0.0.0.0:8080`. Use `8088` for sandbox staging. Always check `ss -tulpn` before assigning ports.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Services | Workspace |
|---|---|---|---|
| Prod | `8088` | `ee-kanban` + worker | `/mnt/telemetry-data/kanban` |
| Dev | `8089` | `ee-kanban-dev` + worker | `/mnt/telemetry-data/kanban-dev` |

**Deploy commands** (run from `~/homelab-iac`):

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific fix branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Ingress routes `kanban.home` → `https://maynard-homelab.dev` and `kanban-dev.home` → dev plane with an amber DEV banner.

### Self-Healing PR Pipeline

1. **Escalation**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot**: `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. **Branch & Test**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. **Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads frozen snapshot, verifies fix.
5. **PR & Merge**: Opens GitHub PR via `GITHUB_TOKEN` (`/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, deploys prod.

### Diskless Alpine Persistence

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence across reboots.

### Common Pitfalls & Fixes

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote command string matches its own process. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a`**: Triggers Jinja2 errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format. Strip `[`/`]`, split on `,`, write back as JSON array.

### Pre-Flight Checklist

Before running any new playbook:

1. Verify `ansible_connection` is `ssh` in both `hosts.yml` and any `host_vars` files.
2. Ping the target: `ansible -i inventory.ini <group> -m ping`.
3. Confirm no stale `host_vars` overrides exist.
4. Check port availability with `ss -tulpn` on the target.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing and analysis. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`). |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:15 PM EST.*
