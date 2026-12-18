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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of reaching `sandbox-pi` (`192.168.1.99`).

SSH keys use the dedicated homelab keypair at `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are active on all managed nodes. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images; avoid port `8080` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | Use `community.general.apk`, no `systemd` |
| `infra-pi-01` (`home:8088`) | Diskless Alpine | OpenRC daemons, `apkovl` persistence |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.
- Avoid inline `-a` strings containing `{uri}` — Jinja2 conflicts with Caddy templates. Use `ansible.builtin.blockinfile` or `ansible -m script` instead.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three environments via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `infra-pi-01.home:8088` |
| `-e target_env=dev` | Dev on `infra-pi-01.home:8089` |
| `-e git_branch=fix/<branch>` | Specific PR branch to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` services and workspace `/mnt/telemetry-data/kanban-dev`. OpenRC scripts and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Diskless Alpine Daemon Prerequisites

OpenRC background processes on diskless Alpine fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Deploy keys must be stored on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) with explicit `StrictHostKeyChecking` options passed to SSH.

## Deployment & Wiring

### Standard Playbook Execution

All playbooks run from `~/homelab-iac` against `inventory.ini`:

```bash
ansible-playbook -i inventory.ini <playbook>.yml
```

Pre-flight check before any new staging playbook:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### EE-Kanban Self-Healing Pipeline

The automated [RCA](/glossary#rca) (Root Cause Analysis) loop operates as follows:

1. **Escalation & Snapshot** — A task hitting `3/3 ESCALATED` triggers `worker.py` to classify `project` vs `harness`. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### File Transfer Patterns

When deploying git-initialized project directories, avoid `scp -r` (fails on read-only `.git/objects/*` files with mode `0444`). Stream via tar instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Pi-hole DNS Integration

Pi-hole v6 `dns.hosts` output uses unquoted bracketed format that breaks `json.loads()`. Parse by stripping `[`/`]`, splitting on `,`, and writing back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth for DNS entries.

### Process Management on Remote Nodes

Avoid `pkill -f` over SSH — the remote command string can match its own shell. Instead, pass a Python snippet via stdin that filters `int(p) != os.getpid()`, launches `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`, and sleeps `0.6s` to ensure the port is bound before returning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **DIMM

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:59 PM EST.*
