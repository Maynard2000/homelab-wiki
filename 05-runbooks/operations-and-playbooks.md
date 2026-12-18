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

**Verified nodes:**

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, ARM64 |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, Docker staging |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC, no systemd |
| `infra-pi-01.home` | Alpine, EE-Kanban prod/dev |

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is deployed to all targets via `ssh-copy-id`. Passwordless `sudo` is active on sandbox nodes.

### Module Selection by OS

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` is available.
- **Docker workloads**: Always use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist. Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification**: Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability after deployment.

### Port Assignments

| Service | Port | Node |
|---|---|---|
| EE-Kanban Prod | `8088` | `infra-pi-01.home` |
| EE-Kanban Dev | `8089` | `infra-pi-01.home` |
| Sandbox staging | `8088` | `sandbox-pi` |
| SSH prototype | `8095` | `sandbox.home` |

> **Warning:** Port `8080` on `sandbox-pi` is occupied by a `python3` service. Always run `ss -tulpn` before assigning sandbox ports.

### EE-Kanban CI/CD Architecture

The `deploy-ee-kanban.yml` playbook supports dual-instance deployment:

- **Prod** (`main` branch): OpenRC services `ee-kanban` + `ee-kanban-worker` on port `8088`, workspace `/mnt/telemetry-data/kanban`.
- **Dev** (`develop` branch): OpenRC services `ee-kanban-dev` + `ee-kanban-dev-worker` on port `8089`, workspace `/mnt/telemetry-data/kanban-dev`.

Deployment commands:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via Alpine `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`, ensuring OpenRC scripts and `/opt/ee-kanban-runner*` survive reboots.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
2. **Known hosts**: If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.
3. **Port availability**: Run `ss -tulpn` on the target to confirm the desired port is free.

### Diskless Alpine Considerations

Diskless Alpine nodes (OpenRC, busybox userland) require special handling:

- Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`).
- Pass `-o StrictHostKeyChecking=no` for background processes where `HOME` is unset.
- Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` for project syncs — `scp -r` fails on read-only `.git/objects/*` files.

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated RCA (Root Cause Analysis) loop:

1. Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, and verifies the failing task reaches `Done`.
5. A PR is opened on GitHub via `GITHUB_TOKEN` for human review and merge.

### Pi-hole DNS Integration

Pi-hole v6 uses `dns.hosts` format that prints unquoted bracketed items. The `pihole.yml` playbook is the source of truth. When parsing `pihole-FTL --config dns.hosts` output, strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Caddy & Jinja2 Conflicts

When passing Caddy redirect rules containing `{uri}` inside Ansible `-a` shell strings, Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

## Learning Corner: Acronyms (TLAs

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:01 AM EST.*
