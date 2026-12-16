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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced playbooks to execute on `ai-master` instead of the intended target.

**Verified node connection summary:**

| Node | OS / Arch | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Local (Ansible host) |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | SSH, `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC) | SSH, `id_ed25519_homelab` |
| `infra-pi-01.home` | Alpine diskless | SSH, OpenRC services |

SSH keys are stored at `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. Always verify connectivity with `ansible -i inventory.ini <group> -m ping` before running new playbooks.

### Alpine Linux Specifics

Alpine nodes (`appliance-pi`, `infra-pi-01`) use `apk` for package management and OpenRC for service control — no `systemd`. Playbooks must use `community.general.apk` for packages and `ansible.builtin.service` for daemon management. Diskless Alpine nodes persist state via `apkovl` overlay tarballs (e.g., `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`).

### Docker Module Naming

The correct FQCN for Docker container management is `community.docker.docker_container`. The older `ansible.builtin.docker_container` is invalid. Port mappings follow `HOST:CONTAINER` syntax.

### Port Reservations

Port `8080` on `sandbox-pi` (`192.168.1.99`) is occupied by an existing `python3` service. Use `8088` for sandbox staging. Always run `ss -tulpn` before assigning new ports.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two instances on `infra-pi-01.home`:

| Instance | Port | Branch | Workspace |
|---|---|---|---|
| Prod | `8088` | `main` | `/mnt/telemetry-data/kanban` |
| Dev | `8089` | `develop` | `/mnt/telemetry-data/kanban-dev` |

**Deploy commands** (run from `~/homelab-iac`):

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Ingress routes `kanban.home` → `https://maynard-homelab.dev` and `kanban-dev.home` → dev instance. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into the `apkovl` overlay on `pihole.home`.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA (Root Cause Analysis) loop:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy prod.

### Known Deployment Gotchas

- **Diskless Alpine `HOME` issue**: OpenRC background processes fail with exit `255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on git repos**: Overwriting read-only `.git/objects/*` (`0444`) fails. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill -f` matches its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### SSH Key Rotation

If a node's host key changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:08 AM EST.*
