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

**Verified connection targets:**

| Host | IP | OS / Notes |
|---|---|---|
| `ai-master` | `192.168.1.102` | Control node, Ubuntu |
| `sandbox-pi` | `192.168.1.99` | ARM64 Pi, Docker |
| `appliance-pi` | `192.168.1.167` | Alpine, OpenRC |
| `infra-pi-01.home` | — | Alpine, EE-Kanban |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. Always verify connectivity with `ansible -i <inventory> <group> -m ping` before running playbooks.

### Node-Specific Package Managers

- **ARM64 Raspberry Pis** (`sandbox-pi`): Always verify container images support `linux/arm64`. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- **Alpine Linux** (`appliance-pi`, `infra-pi-01`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` present.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses port `8088` instead. Always run `ss -tulpn` before assigning new ports. Docker port mappings follow `HOST:CONTAINER` syntax.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban application runs two planes on `infra-pi-01.home`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + worker |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + worker |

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

Persistence is handled via Alpine `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` all survive reboots.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies it as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`
3. Patched code syncs to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped sudoers
4. Frozen snapshot loads into Dev; verifies the failing task reaches `Done`
5. PR opens on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`)

### Common Deployment Gotchas

- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with exit `255`. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote command strings match their own process. Use a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on comma, write back via `pihole-FTL --config`.

### Operational Verification

After any deployment, verify HTTP endpoints from `ai-master` using `delegate_to: localhost` with `ansible.builtin.uri`. For SSH key changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipeline |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **NIC** | Network Interface Card — physical or virtual network adapter |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces systemd) |
| **PR** | Pull Request — proposed code change pending review and merge |
| **RCA** | Root Cause Analysis — systematic investigation of a failure's origin |
| **RAG** | Retrieval-Augmented Generation — augmenting

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:59 AM EST.*
