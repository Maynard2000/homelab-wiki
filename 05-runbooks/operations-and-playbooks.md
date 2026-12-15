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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override with `ansible_connection: local` once caused playbooks to execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Profiles

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | DNS + apkovl persistence |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container` (which does not exist).
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, port `8080` is occupied by a `python3` service — use `8088` or higher for staging.
- On Alpine (`appliance-pi`), use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services (no `systemd`).
- Always verify container images support `linux/arm64` before deploying to Raspberry Pi nodes.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e target_env=dev -e git_branch=fix/<branch>` | Specific PR to Dev |

Prod and Dev run as separate OpenRC services (`ee-kanban` / `ee-kanban-dev`) with independent workspaces under `/mnt/telemetry-data/`. Persistence is achieved by committing OpenRC scripts and config into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a remote node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity and correct `ansible_connection`.
2. **Port audit**: Run `ss -tulpn` on the target to identify occupied ports before assigning new bindings.
3. **Host vars audit**: Check for stale `host_vars/*.yml` files that may override inventory settings.

### Common Deployment Patterns

**Container deployment** (e.g., Nginx on `sandbox-pi`):
- Use `community.docker.docker_container` with explicit `published_ports`.
- Delegate HTTP verification to `localhost` (`ai-master`) via `delegate_to: localhost` using `ansible.builtin.uri` to confirm LAN reachability.

**File streaming** (avoiding `.git` permission errors):
- Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead of `scp -r` to avoid read-only `.git/objects` conflicts.

**Caddy config with `{uri}`**:
- Never pass `redir https://...{uri}` inside `ansible -m shell -a` — Jinja2 will interpret `{uri}` as a template variable. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

**Pi-hole DNS hosts**:
- `pihole-FTL --config dns.hosts` outputs unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back as a proper JSON array. Keep `playbooks/pihole.yml` as the source of truth.

### Self-Healing PR Pipeline (EE-Kanban)

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the file, and runs `pytest -v`.
3. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, replays the frozen snapshot, and verifies the task reaches `Done`.
4. A PR is opened on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews and merges to `main`, then deploys prod.

### Diskless Alpine Considerations

On diskless Alpine nodes, OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on the persistent mSATA mount (e.g., `/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:54 AM EST.*
