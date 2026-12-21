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

**Verified connection pattern:**

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Always run this ping test before executing any new staging playbook.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC, busybox) | Use `community.general.apk`, no systemd |
| `ai-master` (`192.168.1.102`) | Control node | SSH key: `id_ed25519_homelab` |

On `appliance-pi`, there is no `systemd` — use `ansible.builtin.service` with OpenRC. Package management uses `community.general.apk` instead of `apt` or `dnf`.

### Docker & Port Rules

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Port mappings follow `HOST:CONTAINER` order.
- Port `8080` is reserved on `sandbox-pi` — use `8088` for staging.
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### SSH Key Management

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01.home`:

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
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

### Service Persistence (Alpine/OpenRC)

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for diskless persistence.

### Self-Healing PR Pipeline

1. **Escalation**: Task hits `3/3 ESCALATED` → `worker.py` classifies `project` vs `harness` bug.
2. **Snapshot**: `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. **Branch & Test**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches, runs `pytest -v`.
4. **Dev Replay Gate**: Syncs to `/opt/ee-kanban-runner-dev`, restarts services, verifies fix.
5. **PR & Merge**: Opens GitHub PR via `GITHUB_TOKEN`, human reviews, merge to `main`, deploy prod.

### Common Deployment Gotchas

- **`pkill -f` self-termination**: Remote `pkill` can kill its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **`scp -r` on `.git/objects`**: Read-only `0444` git objects cause failures. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 conflicts. Use `ansible -m script` or `blockinfile` instead of inline shell strings.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format — strip `[`/`]`, split on `,`, write back as JSON array.

### Manual Project Porting (Prod → Dev)

```bash
ssh maynard@infra-pi-01.home "python3 /mnt/telemetry-data/kanban-dev/import_project_from_prod.py <PROJECT_ID>"
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant document context |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., DNS, CI) |
| **`apkovl`** | Alpine Package Overlay — a tarball preserving custom packages and configs on diskless Alpine systems |
| **`host_vars`** | Ansible variable files

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:04 PM EST.*
