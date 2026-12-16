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

**Verified connection pattern:**

```bash
ansible -i inventory.ini <group> -m ping
```

Always run this before executing any new or staging playbook.

### SSH Key Management

The homelab uses a dedicated Ed25519 key (`~/.ssh/id_ed25519_homelab`) for Ansible SSH connections. When a node's IP changes, remove the stale host key entry:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC) | Use `community.general.apk`, no systemd |
| `infra-pi-01.home` (`:8088`) | Alpine (OpenRC) | Diskless; `apkovl` overlay on `pihole.home` |

On `appliance-pi`, package management uses `community.general.apk` and service management uses `ansible.builtin.service` (OpenRC, not systemd). Docker containers on `sandbox-pi` must use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist.

### Reserved Ports

Port `8080` on `sandbox-pi` (`192.168.1.99`) is occupied by an existing `python3` service. Always check `ss -tulpn` before assigning sandbox ports. The verified staging port is `8088`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban application runs as a dual-instance setup on `infra-pi-01.home`:

| Instance | Port | Branch | Ingress |
|---|---|---|---|
| Prod | `8088` | `main` | `kanban.home` |
| Dev | `8089` | `develop` | `kanban-dev.home` |

**Deployment commands** (from `~/homelab-iac`):

```bash
# Deploy Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### OpenRC Service Persistence

On diskless Alpine nodes, OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. This ensures services survive reboots on diskless hardware.

### Self-Healing PR Pipeline

The automated RCA (Root Cause Analysis) loop operates as follows:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, and deploy `target_env=prod`.

### Common Deployment Gotchas

- **`scp -r` on git-initialized directories** fails on subsequent deploys due to read-only `.git/objects/*` files. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination** — remote command strings matching the kill pattern terminate the SSH shell itself. Fix: pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a` strings** triggers Jinja2 template errors. Fix: use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format** — `pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Fix: strip brackets, split on `,`, and write back as a proper JSON array.

### Manual Project Porting (Prod → Dev)

```bash
ssh maynard@infra-pi-01.home \
  "python3 /mnt/telemetry-data/kanban-dev/import_project_from_prod.py <PROJECT_ID>"
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipelines

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:23 AM EST.*
