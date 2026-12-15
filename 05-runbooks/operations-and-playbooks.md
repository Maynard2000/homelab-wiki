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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override with `ansible_connection: local` once caused playbooks to silently execute on `ai-master` instead of the intended target.

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Profiles

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, LLM host |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, EE-Kanban |
| `pihole.home` | DNS | Pi-hole v6, apkovl |

### EE-Kanban Dual-Instance Architecture

The EE-Kanban deployment uses a dual-plane model on `infra-pi-01.home`:

- **Prod Plane** (`:8088`): OpenRC services `ee-kanban` + `ee-kanban-worker`, workspace `/mnt/telemetry-data/kanban`, ingress `kanban.home`.
- **Dev Plane** (`:8089`): OpenRC services `ee-kanban-dev` + `ee-kanban-dev-worker`, workspace `/mnt/telemetry-data/kanban-dev`, ingress `kanban-dev.home`.

Persistence is achieved by committing OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `~/homelab-iac`:

```bash
# EE-Kanban Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# EE-Kanban Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Port Assignments & Constraints

| Host | Port | Service |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | `8088` | Nginx staging |
| `infra-pi-01.home` | `8088` | EE-Kanban Prod |
| `infra-pi-01.home` | `8089` | EE-Kanban Dev |
| `sandbox.home` | `8095` | SSH prototype staging |

**Avoid port `8080` on `sandbox-pi`** — a `python3` service already binds `0.0.0.0:8080`. Always check `ss -tulpn` before assigning sandbox ports.

### Alpine / OpenRC Considerations

Alpine nodes (`appliance-pi`, `infra-pi-01`) use `apk` + OpenRC — no `systemd`. Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers on Alpine require `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop:

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness`. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge**: Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Common Gotchas

- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause exit code `1`/`255`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: The remote command string matches its own pattern. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:06 PM EST.*
