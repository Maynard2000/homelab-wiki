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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to execute on `ai-master` instead of the intended target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, SSH keys |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, EE-Kanban |

SSH authentication uses the key `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. Always verify connectivity before running playbooks:

```bash
ansible -i inventory.ini sandbox -m ping
```

### Hardware Resilience Rules

- **Never** hardcode RAM size, DIMM counts, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names (`enp9s0`, `eth0`) in `profile_infra.yaml`, playbooks, or systemd units.
- Keep `profile_infra.yaml` declarative for roles and intended services only.
- Treat mutable hardware facts as discovered at runtime, not declared at rest.

### Alpine Linux Considerations

Alpine nodes (`appliance-pi`, `infra-pi-01`) use `apk` + OpenRC — no `systemd`, busybox userland. Use `community.general.apk` for package management and `ansible.builtin.service` with `service_manager: openrc`. Docker containers on ARM64 nodes must support `linux/arm64` architecture.

### Port Assignments & Conflicts

| Host | Port | Service |
|---|---|---|
| `sandbox-pi` | `8088` | Nginx staging |
| `infra-pi-01` | `8088` | EE-Kanban prod |
| `infra-pi-01` | `8089` | EE-Kanban dev |
| `sandbox-pi` | `8095` | SSH prototype staging |

Port `8080` on `sandbox-pi` is reserved (occupied by a `python3` service). Always check `ss -tulpn` before assigning new ports. Docker port mappings follow `HOST:CONTAINER` syntax.

## Deployment & Wiring

### EE-Kanban Deployment

The dual-instance CI/CD pipeline deploys to `infra-pi-01.home` with separate prod and dev planes:

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` on port `8088`. Dev runs `ee-kanban-dev` + `ee-kanban-dev-worker` on port `8089`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

1. **Escalation**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot & Branch**: `replay_gate.snapshot_project_for_rca()` freezes project state; `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches, and runs `pytest -v`.
3. **Live Dev Replay**: Patched code syncs to `/opt/ee-kanban-runner-dev`, restarts dev services, loads frozen snapshot, verifies fix.
4. **PR & Merge**: Opens GitHub PR via `GITHUB_TOKEN`. Human reviews, merges to `main`, deploys prod.

### Known Gotchas & Fixes

- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with `exit status 255`. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` over read-only `.git/objects`**: Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill` matches its own SSH command string. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items. Strip `[`/`]`, split on `,`, write back via `pihole-FTL --config`.

### SSH Key Rotation

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:07 AM EST.*
