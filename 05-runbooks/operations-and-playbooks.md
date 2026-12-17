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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh`, never `local`, when targeting remote nodes. A stale `host_vars` override file once silently forced `ansible_connection: local`, causing playbooks to execute on `ai-master` instead of the intended target.

**Verified connection pattern:**

```bash
ansible -i inventory.ini <group> -m ping
```

Always run this before executing any new or staging playbook.

### SSH Key Management

The homelab uses a dedicated Ed25519 key (`~/.ssh/id_ed25519_homelab`) for Ansible operations. When a node's IP changes, remove the stale entry on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Constraint | Key Rule |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC, no systemd) | Use `community.general.apk` |
| `infra-pi-01` (`home:8088`) | Diskless Alpine + mSATA | OpenRC daemons, `apkovl` overlay |

### Docker Module Naming

Use `community.docker.docker_container` — the older `ansible.builtin.docker_container` is invalid. Docker port mappings follow `HOST:CONTAINER` syntax. Avoid port `8080` on `sandbox-pi` (already bound by a `python3` service); use `8088` instead.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban application runs a prod/dev split on `infra-pi-01`:

| Instance | Port | Branch | Ingress |
|---|---|---|---|
| Prod | `8088` | `main` | `kanban.home` |
| Dev | `8089` | `develop` | `kanban-dev.home` |

**Deploy commands** (from `~/homelab-iac`):

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### OpenRC Service Persistence

On diskless Alpine nodes, OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence across reboots.

### Self-Healing PR Pipeline

The automated [RCA](/glossary#rca) (Root Cause Analysis) loop:

1. **Escalation** — A task hitting `3/3 ESCALATED` triggers `worker.py` to classify the bug as `project` vs `harness`.
2. **Snapshot** — `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. **Branch & Test** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. **Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
5. **PR & Merge** — Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys `target_env=prod`.

### Common Deployment Gotchas

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own process. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 template errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Manual Project Porting (Prod → Dev)

```bash
ssh maynard@infra-pi-01.home \
  "python3 /mnt/telemetry-data/kanban-dev/import_project_from_prod.py <PROJECT_ID>"
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **DNS** | Domain Name System — translates domain names to IP addresses; Pi-hole acts as a DNS sinkhole |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **NIC** | Network Interface Card — physical or virtual network hardware (e.g., `enp9s0`) |
| **OpenRC** | A dependency-based

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:53 AM EST.*
