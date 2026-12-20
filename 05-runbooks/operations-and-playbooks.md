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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/sandbox-pi.yml` override once silently forced playbooks to execute on `ai-master` instead of the intended target.

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are active on sandbox and appliance nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Quirks |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no systemd |
| `infra-pi-01.home` | Diskless Alpine; mSATA mount |

On `appliance-pi`, use `community.general.apk` and `ansible.builtin.service` (not `systemd`). On `sandbox-pi`, avoid port `8080` (already bound by a Python service) and use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + worker |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + worker |

Deployment commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`, all committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Ports & Ingress

| Service | Host | Port | Ingress |
|---|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` | `kanban.home` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` | `kanban-dev.home` |
| Sandbox staging | `sandbox.home` | `8095` | — |

Ingress routes through Caddy, mapping `*.maynard-homelab.dev` to local services. When writing Caddy redirect rules containing `{uri}` inside Ansible shell strings, use `ansible -m script` or `blockinfile` instead of inline `-a` strings to avoid Jinja2 template conflicts.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated self-healing loop:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped sudoers, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, and deploy `target_env=prod`.

### Diskless Alpine Gotchas

On diskless Alpine nodes (`infra-pi-01.home`), OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.

When copying git-initialized project directories, avoid `scp -r` (fails on read-only `.git/objects/*` files). Instead, stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.

For process management over SSH, avoid `pkill -f` (self-termination risk). Pass a Python snippet via stdin that filters `int(p) != os.getpid()`, launches `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`, and sleeps `0.6s` so the port is bound before returning.

### Pre-Flight Checklist

Before running any new playbook:

1. Verify `ansible_connection` is `ssh` (not `local`) in both `hosts.yml` and any `host_vars/` overrides.
2. Ping the target: `ansible -i inventory.ini <group> -m ping`.
3. Check port availability on target: `ss -tulpn`.
4. Confirm Docker image architecture matches target (ARM64 for Pi nodes).
5. For Alpine targets, confirm `apk` package manager and OpenRC service names.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:15 AM EST.*
