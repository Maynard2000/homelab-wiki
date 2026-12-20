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

| Hostname | IP | OS / Notes |
|---|---|---|
| `ai-master` | `192.168.1.102` | Control node, SSH key source |
| `sandbox-pi` | `192.168.1.99` | ARM64 Pi, Docker host |
| `appliance-pi` | `192.168.1.167` | Alpine, OpenRC, no systemd |
| `infra-pi-01` | `pihole.home` | Alpine diskless, EE-Kanban prod |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on `sandbox-pi`. Always verify connectivity before running playbooks:

```bash
ansible -i inventory.ini sandbox -m ping
```

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, port `8080` is reserved (existing `python3` service). Use `8088` or higher.
- On Alpine (`appliance-pi`), use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services.
- Avoid inline `-a` shell strings containing `{uri}` — Jinja2 template syntax conflicts. Use `ansible.builtin.blockinfile` or `ansible -m script` instead.

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs a prod/dev split on `infra-pi-01`:

| Instance | Port | Workspace |
|---|---|---|
| Prod (`main` branch) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop` branch) | `8089` | `/mnt/telemetry-data/kanban-dev` |

Deploy commands:

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via Alpine `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` all survive reboots through this mechanism.

## Deployment & Wiring

### Pre-Flight Checks

1. **Verify SSH reachability** — `ansible -i inventory.ini <group> -m ping`
2. **Check port availability** — `ss -tulpn` on target before assigning new ports
3. **Confirm no stale `host_vars`** — search inventory tree for `ansible_connection: local` overrides
4. **Validate container architecture** — on ARM64 nodes (`sandbox-pi`), confirm images support `linux/arm64`

### Known Deployment Pitfalls

- **`scp -r` on git repos**: Subsequent deploys fail on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill` can match its own SSH shell. Use a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed text, not valid JSON. Strip brackets, split on commas, write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with exit 255. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `-o StrictHostKeyChecking=no`.

### Self-Healing PR Pipeline (EE-Kanban)

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`
3. Patched code syncs to Dev (`:8089`), restarts services via scoped sudoers, replays the frozen snapshot
4. Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`)
5. Human reviews, merges to `main`, deploys prod

### Node Discovery & Key Rotation

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **OpenRC** | A service manager used by Alpine Linux (alternative to systemd) |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:27 AM EST.*
