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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` file with `ansible_connection: local` once silently overrode `hosts.yml`, causing playbooks to execute on `ai-master` instead of the intended target.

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

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- On Alpine (`appliance-pi`), use `community.general.apk` and `ansible.builtin.service` — there is no `systemd`.
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` or higher.
- Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors; use `ansible -m script` or `blockinfile` instead.

### EE-Kanban CI/CD

The `deploy-ee-kanban.yml` playbook supports dual-instance deployment:

| Command | Target |
|---|---|
| `-e target_env=prod` | `infra-pi-01.home:8088` |
| `-e target_env=dev` | `infra-pi-01.home:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Persistence is handled via Alpine `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` all survive reboots through this mechanism.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new or modified node:

1. **Ping test:** `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity and correct `ansible_connection`.
2. **Port audit:** Run `ss -tulpn` on the target to verify no conflicts before assigning container ports.
3. **Architecture check:** On ARM64 nodes (`sandbox-pi`), verify all container images support `linux/arm64`.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA (Root Cause Analysis) loop:

1. Task hits `3/3 ESCALATED` → worker classifies as `project` vs `harness` bug.
2. For harness bugs: `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, replays the frozen snapshot, and verifies the task reaches `Done`.
5. Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews and merges to `main`, then deploys prod.

### Diskless Alpine Daemon Patterns

On diskless Alpine nodes, OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. The fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking=no -o UserKnownHostsFile=<path>` flags.

When streaming project files to remote nodes, avoid `scp -r` on git-initialized directories (read-only `.git/objects/*` files cause failures). Instead: `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.

### Pi-hole DNS Integration

Pi-hole v6 `dns.hosts` output uses unquoted bracketed format that breaks `json.loads()`. The `pihole.yml` playbook strips brackets, splits on commas, and writes back via `pihole-FTL --config dns.hosts '<json_array>'`. This playbook serves as the source of truth for DNS entries across the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipelines |
| **RCA** | Root Cause Analysis — automated diagnosis of why a task failed |
| **SSH** | Secure Shell — encrypted remote login protocol used by Ansible for all node communication |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **apkovl** | Alpine Package Overlay — a tarball preserving custom packages/configs across reboots on diskless Alpine |
| **apkovl.tar.gz** | The compressed

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:47 AM EST.*
