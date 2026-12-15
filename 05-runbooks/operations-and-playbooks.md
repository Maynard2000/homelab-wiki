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

SSH key used across the cluster: `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Profiles

| Node | OS / Arch | Role |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Linux | Ansible control node |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | Edge appliance |
| `infra-pi-01` (`home:8088`) | Alpine/OpenRC | EE-Kanban prod |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container` (which does not exist).
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, port `8080` is occupied by a `python3` service — use `8088` or higher.
- On Alpine nodes (`appliance-pi`), use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services.
- Caddy `{uri}` inside Ansible `-a` shell strings triggers Jinja2 errors — use `ansible.builtin.blockinfile` or `ansible -m script` instead.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` + `ee-kanban-worker` / `ee-kanban-dev` + `ee-kanban-dev-worker`) on `infra-pi-01.home`, backed by `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev` respectively. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Test**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **PR & Merge**: Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys prod.

### Operational Patterns

- **Diskless Alpine SSH**: Store deploy keys on persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no` since `HOME` is unset in OpenRC daemons.
- **File copying**: Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` permission errors.
- **Process management**: Use `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)` with a PID filter (`int(p) != os.getpid()`) to avoid `pkill -f` self-termination over SSH.
- **Pi-hole v6 `dns.hosts`**: Strip brackets, split on commas, write back via `pihole-FTL --config dns.hosts '<json>'`. Keep `playbooks/pihole.yml` as source of truth.

### Pre-Flight Checklist

1. Verify SSH connectivity: `ansible -i inventory.ini <target> -m ping`
2. Check port availability: `ss -tulpn` on target node
3. Confirm `ansible_connection: ssh` in both `hosts.yml` and any `host_vars`
4. Run playbook in check mode: `ansible-playbook --check <playbook>`
5. Execute and verify HTTP endpoint from `ai-master` via `delegate_to: localhost`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **RCA** | Root Cause Analysis — systematic process to identify bug origins |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with fetched context |
| **TLA** | Three-Letter Acronym |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces systemd) |
| **apkovl** | Alpine Package Overlay — tar

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:34 PM EST.*
