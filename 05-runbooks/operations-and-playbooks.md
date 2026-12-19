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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` with passwordless `sudo` enabled on managed nodes. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | Use `community.general.apk`, no systemd |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless; persist via `apkovl` overlay |

On `sandbox-pi`, port `8080` is occupied by an existing `python3` service. Use `8088` or higher for sandbox staging. Always check `ss -tulpn` before assigning ports. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`), and port mappings follow `HOST:CONTAINER` syntax.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook manages two planes on `infra-pi-01.home`:

| Instance | Port | Workspace | Ingress |
|---|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` | `kanban.home` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` | `kanban-dev.home` |

Deploy commands:

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence across diskless reboots.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a target, always validate connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This catches stale `host_vars`, SSH key issues, and connection method misconfiguration before destructive operations begin.

### HTTP Verification Pattern

After deploying containerized services, verify reachability from `ai-master` using `delegate_to: localhost` with `ansible.builtin.uri`. This confirms end-to-end LAN access rather than just local process existence.

### Alpine Diskless Persistence

On diskless Alpine nodes (`infra-pi-01.home`), all mutable state must be captured in the `apkovl` overlay. OpenRC service scripts, deploy keys (stored on persistent mSATA at `/mnt/telemetry-data/kanban/.ssh/`), and sudoers fragments are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. Background processes must explicitly set `HOME` and use `StrictHostKeyChecking=no` since `/.ssh/known_hosts` is not writable on the root filesystem.

### File Transfer Gotchas

When deploying git-initialized project directories, avoid `scp -r` which fails on read-only `.git/objects/*` files (`0444` permissions). Instead, stream via:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated RCA (Root Cause Analysis) loop:

1. Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the failure.
2. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped sudoers, loads the frozen snapshot, and verifies the failing task reaches `Done`.
5. A PR is opened on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human review and merge to `main` triggers production deploy.

### Jinja2 & Shell String Pitfalls

When passing Caddy redirect syntax (`{uri}`) inside `ansible -m shell -a` strings, Jinja2 template conflicts occur. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing curly-brace variables.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **DNS** | Domain Name System — translates human-readable hostnames to IP addresses |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **LL

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:49 PM EST.*
