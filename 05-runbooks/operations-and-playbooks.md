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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override can silently re-route playbooks to execute on `ai-master` instead of the intended target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine Linux, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |
| `pihole.home` | DNS | Pi-hole v6, apkovl host |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are required on all targets. When a host IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Alpine Linux Considerations

Alpine nodes (`appliance-pi`, `infra-pi-01.home`) use `apk` + OpenRC — no `systemd`, busybox userland. Playbooks targeting these nodes must use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers on Alpine require `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Allocation

Port `8080` on `sandbox-pi` is reserved by an existing `python3` service. Always run `ss -tulpn` before assigning sandbox ports. Verified working ports:

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| Sandbox staging | `sandbox-pi` | `8088` |
| SSH prototype | `sandbox.home` | `8095` |

## Deployment & Wiring

### Running Playbooks

Always verify connectivity before running a playbook:

```bash
ansible -i inventory.ini <group> -m ping
```

For EE-Kanban deployments:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

### EE-Kanban CI/CD Pipeline

The self-healing PR pipeline operates across two planes on `infra-pi-01.home`:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify bugs. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches modular files, runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads frozen snapshot, verifies fix.
4. **Pull Request & Human Merge** — Opens PR via `GITHUB_TOKEN`, human reviews on GitHub, merges to `main`, deploys prod.

### Persistence & Service Management

On diskless Alpine nodes, OpenRC scripts and `/etc/sudoers.d/` entries are committed into `infra-pi-01.apkovl.tar.gz` hosted on `pihole.home`. The EE-Kanban daemon requires LLM settings saved at least once (creating `config.json`) and the daemon toggled ON in the UI to set `runner_active: true`.

### Common Gotchas

- **Caddy `{uri}` in Ansible shell strings** triggers Jinja2 errors — use `ansible.builtin.blockinfile` instead.
- **`scp -r` on git-initialized dirs** fails on read-only `.git/objects` — stream via `tar --exclude=.git`.
- **`pkill -f` self-termination** — pass Python via stdin with PID filtering and `start_new_session=True`.
- **Pi-hole v6 `dns.hosts`** prints unquoted bracketed items — strip brackets, split on comma, write back as JSON array.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Jinja2** | Templating engine used by Ansible for dynamic variable substitution |
| **OpenRC** | Init system used by Alpine Linux (alternative to systemd) |
| **RCA** | Root Cause Analysis — automated diagnosis of failed tasks |
| **SSH** | Secure Shell — encrypted remote login protocol used by Ansible |
| **TLA** | Three-Letter Acronym |
| **apkovl** | Alpine Package Overlay — tarball persisting config on diskless Alpine |
| **apk** | Alpine Package Keeper — package manager for Alpine Linux |
| **hub-and-spoke** | Architecture where one control node pushes config to many edge nodes |
| **Flux-Resilient Standard** | Rule: never hardcode mutable hardware state in configs |
| **Scout & Surgeon** |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:40 PM EST.*
