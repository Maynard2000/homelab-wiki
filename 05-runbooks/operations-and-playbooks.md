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

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine Linux, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are provisioned on sandbox nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Docker & Port Conventions

Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Docker port mappings follow `HOST:CONTAINER` syntax. Port `8080` is reserved on `sandbox-pi` — use `8088` or higher for staging containers. Always check `ss -tulpn` before assigning ports, and verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### Alpine Linux Targets

Alpine nodes (`appliance-pi`, `infra-pi-01`) use `apk` + OpenRC with no `systemd` and busybox userland. Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Diskless Alpine nodes persist overlays via `apkovl` archives (e.g., `infra-pi-01.apkovl.tar.gz` on `pihole.home`).

### EE-Kanban Deployment

The EE-Kanban service runs dual instances on `infra-pi-01.home`:

| Instance | Port | Branch |
|---|---|---|
| Prod | `8088` | `main` |
| Dev | `8089` | `develop` |

Deploy commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into the `apkovl` overlay for persistence across reboots.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — always verify connectivity before running playbooks.
2. **Port audit**: `ss -tulpn` on target to confirm no conflicts.
3. **Known hosts**: Clear stale entries if IPs changed.
4. **`host_vars` audit**: Ensure no stale override files force `ansible_connection: local`.

### Common Deployment Gotchas

- **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Fix: pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **`scp -r` on `.git` directories**: Read-only `.git/objects/*` files (`0444`) cause exit code `1`/`255`. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Fix: use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format**: `pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Fix: strip brackets, split on `,`, write back as JSON array.

### Self-Healing PR Pipeline (EE-Kanban)

Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` patches and runs `pytest -v`, then syncs to Dev (`:8089`) for live replay verification. A PR is opened on GitHub via `GITHUB_TOKEN` for human review and merge.

### Operational Runbook Structure

Runbooks are organized under `docs/` in the IaC repo and tracked by `_wiki_planner.py` with a watch on `docs/`. The planner iterates `profile_infra.yaml` nodes to generate per-host runbook stubs. Future projects are tracked in `future-projects.md`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **APKOVl** | Alpine Package Overlay — a tarball that persists customizations on diskless Alpine nodes |
| **RCA

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:53 PM EST.*
