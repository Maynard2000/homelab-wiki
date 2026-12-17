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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override with `ansible_connection: local` once caused playbooks to execute on `ai-master` instead of the intended target.

SSH keys use the dedicated homelab keypair at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH with this key.

### Node Reference

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Ansible control node |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | Pi-hole DNS, apkovl storage |

### Platform-Specific Rules

- **ARM64 nodes** (`sandbox-pi`): Always verify container images support `linux/arm64`. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Docker port mappings follow `HOST:CONTAINER` order.
- **Alpine Linux** (`appliance-pi`): Uses `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service` modules.
- **Port `8080`** is reserved on `sandbox-pi` — avoid binding containers to it.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment-specific deploys via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | `infra-pi-01.home:8088` |
| `-e target_env=dev` | `infra-pi-01.home:8089` |
| `-e git_branch=fix/<branch>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` + `ee-kanban-dev-worker` at `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i inventory.ini <group> -m ping` before executing new playbooks.
2. **Port audit**: Run `ss -tulpn` on target nodes before assigning container ports.
3. **Known hosts**: If IP changes occur, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Common Deployment Patterns

**Container deployment** (sandbox staging):
```bash
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
```

**Pi-hole DNS config**: The `pihole.yml` playbook manages `dns.hosts` entries. Pi-hole v6 outputs unquoted bracketed items — strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

**Caddy redirects**: Passing `{uri}` inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated RCA loop:

1. Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. Live Dev replay gate syncs patched code, restarts services, loads the frozen snapshot, and verifies the failing task reaches `Done`.
5. A PR is opened on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`).

### Diskless Alpine Gotchas

- OpenRC background processes fail with `exit status 255` if `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.
- Copying git-initialized directories via `scp -r` fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- `pkill -f` in remote SSH commands can self-terminate the shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **RCA** | Root Cause Analysis — systematic investigation into why a failure occurred |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — a tarball preserving Alpine system state across rebo

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:27 PM EST.*
