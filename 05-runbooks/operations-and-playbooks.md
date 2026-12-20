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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/sandbox-pi.yml` override once silently forced playbooks to execute on `ai-master` instead of the intended target.

**Verified node connections:**

| Node | OS / Role | SSH Key |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | — |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, staging | `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | `id_ed25519_homelab` |

Before running any new playbook, always verify connectivity:

```bash
ansible -i inventory.ini <group> -m ping
```

### Package Managers & Init Systems

Edge nodes run heterogeneous OSes. `sandbox-pi` uses standard `apt` with `systemd`. `appliance-pi` runs Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Ansible tasks must use `community.general.apk` and `ansible.builtin.service` for Alpine targets.

### Docker Module

Always use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist. Docker port mappings follow `HOST:CONTAINER` syntax. On `sandbox-pi`, port `8080` is reserved by an existing `python3` service; use `8088` or higher for sandbox staging.

### Flux-Resilient Hardware Standard

Never hardcode mutable hardware state in `profile_infra.yaml`, Ansible playbooks, or systemd units. This includes RAM size, DIMM counts, GPU model, `/dev/sd*`/`/dev/nvme*` paths, and NIC names like `enp9s0`/`eth0`. Keep `profile_infra.yaml` declarative for roles and intended services only.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a dual-plane architecture on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main` branch) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop` branch) | `8089` | `/mnt/telemetry-data/kanban-dev` |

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

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for diskless Alpine resilience.

### Self-Healing PR Pipeline

The automated RCA (Root Cause Analysis) loop works as follows:

1. **Escalation & Snapshot** — Any task hitting `3/3 ESCALATED` triggers `worker.py` to classify the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the previously failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, and deploy `target_env=prod`.

### Known Gotchas & Fixes

- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` flags.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause `scp` to fail on subsequent deploys. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill -f` matches its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur when passing `redir https://...{uri}` inline. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: `pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back as a proper JSON array.

### SSH Key Management

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:44 AM EST.*
