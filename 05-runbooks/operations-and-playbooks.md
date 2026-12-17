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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced `local` execution, running playbooks on `ai-master` instead of the intended target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | SSH key: `id_ed25519_homelab` |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC, no systemd |

**Pre-flight check:** Always run `ansible -i <inventory> <group> -m ping` before executing any new playbook.

### SSH Key Management

If a node's IP changes or the host key rotates, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- On Alpine nodes, use `community.general.apk` and `ansible.builtin.service` (OpenRC, not systemd).
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` instead.
- Verify open ports with `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint checks should use `delegate_to: localhost` to verify LAN reachability from `ai-master`.

### Caddy & Jinja2 Conflicts

Passing Caddy redirect strings containing `{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

**Deploy commands** (run from `~/homelab-iac`):

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Services are managed via OpenRC (`ee-kanban`, `ee-kanban-worker`, `ee-kanban-dev`, `ee-kanban-dev-worker`). OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness`. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Diskless Alpine Daemon Pitfalls

Interactive SSH as `maynard` works, but OpenRC background processes fail with `exit status 255` because `HOME` is unset or `/.ssh/known_hosts` is not writable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no` explicitly.

### Safe File Sync Over SSH

`scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Stream project files instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### `pkill -f` Self-Termination Fix

`ssh host "pkill -f 'http.server 8095'; nohup ... &"` kills its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`, launches `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`, and sleeps `0.6s` so the port is bound before returning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **CICD

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:05 AM EST.*
