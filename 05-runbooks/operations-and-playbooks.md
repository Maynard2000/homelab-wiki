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

| Node | Role / OS | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node, ARM64 | Local (control) |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, Docker | SSH, `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | SSH, `id_ed25519_homelab` |
| `infra-pi-01.home` | Alpine, diskless | SSH, OpenRC services |

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox and appliance nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Module Selection

- **Alpine Linux nodes** (`appliance-pi`, `infra-pi-01`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` is available.
- **Docker containers**: Always use `community.docker.docker_container` — `ansible.builtin.docker_container` is invalid. Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification**: Delegate checks to `localhost` (`ai-master`) via `delegate_to: localhost` using `ansible.builtin.uri` to verify end-to-end LAN reachability.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` (`192.168.1.99`) is occupied by an existing `python3` service. Always run `ss -tulpn` before assigning sandbox ports. The sandbox staging port is `8088`. EE-Kanban uses `8088` (prod) and `8089` (dev) on `infra-pi-01.home`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs as a dual-instance setup on `infra-pi-01.home`:

| Instance | Port | Branch | Workspace |
|---|---|---|---|
| Prod | `8088` | `main` | `/mnt/telemetry-data/kanban` |
| Dev | `8089` | `develop` | `/mnt/telemetry-data/kanban-dev` |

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

OpenRC services (`ee-kanban`, `ee-kanban-worker`, `ee-kanban-dev`, `ee-kanban-dev-worker`) are persisted via `apkovl` overlay on `pihole.home`. Ingress routes `kanban.home` and `kanban-dev.home` through Caddy to `https://maynard-homelab.dev`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, syncs to the Dev plane on `:8089`, replays the frozen snapshot, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Diskless Alpine Gotchas

- **OpenRC `HOME` & `known_hosts`**: Background processes fail with `exit status 255` if `HOME` is unset. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`).
- **`scp -r` over git repos**: Fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: The remote command string matches its own pattern. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### Pre-Flight Checklist

1. Verify `ansible_connection` is `ssh` in both `hosts.yml` and any `host_vars` files.
2. Run `ansible -i <inventory> <group> -m ping` before any new playbook.
3. Check `ss -tulpn` on target for port conflicts.
4. Confirm SSH key is installed via `ssh-copy-id`.
5. For Alpine nodes, confirm `community.general.apk` is available.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:21 AM EST.*
