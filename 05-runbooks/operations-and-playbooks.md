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

**Verified working pattern:** Always run `ansible -i <inventory> <group> -m ping` before executing any new or staging playbook.

SSH keys use the dedicated homelab identity at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | `apk` + busybox, no `systemd` |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless, `apkovl` overlay |

For Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment targeting via extra vars:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Prod runs on `infra-pi-01.home:8088` with workspace `/mnt/telemetry-data/kanban`. Dev runs on `infra-pi-01.home:8089` with workspace `/mnt/telemetry-data/kanban-dev`. Both use OpenRC services and persist via `apkovl` overlay committed on `pihole.home`.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| Sandbox staging | `sandbox-pi` | `8088` |
| SSH prototype | `sandbox.home` | `8095` |

**Port `8080` is reserved** on `sandbox-pi` — an existing `python3` service binds `0.0.0.0:8080`. Always check `ss -tulpn` before assigning sandbox ports.

### Known Deployment Gotchas

1. **Diskless Alpine `HOME` & `known_hosts`**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

2. **`scp -r` on git-initialized directories**: Subsequent deploys fail when `scp` tries to overwrite read-only `.git/objects/*` files. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.

3. **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Fix: pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

4. **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur when passing `redir https://...{uri}` inline. Fix: use `ansible -m script` or `ansible.builtin.blockinfile` instead.

5. **Pi-hole v6 `dns.hosts` format**: `pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Fix: strip brackets, split on `,`, write back as a proper JSON array.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: tasks hitting `3/3 ESCALATED` trigger snapshot freezing under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline checks out `fix/<rca-id>`, patches modular files, runs `pytest -v`, replays against the Dev instance on `:8089`, and opens a GitHub PR for human review. Merge to `main` on `ai-master` triggers production deploy.

### SSH Key Rotation

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **RCA** | Root Cause Analysis — automated classification and patching of failures |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated build-test-deploy pipelines |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **`apkovl`** | Alpine Package Overlay — a tar

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:18 PM EST.*
