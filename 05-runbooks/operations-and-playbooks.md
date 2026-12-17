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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of reaching `sandbox-pi` (`192.168.1.99`). Always verify with `ansible -i <inventory> <group> -m ping` before running new playbooks.

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are active on sandbox and appliance nodes. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images; avoid port `8080` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | Use `community.general.apk`, `ansible.builtin.service` |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless; persist via `apkovl` overlay |

### Docker & Port Gotchas

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Docker port mappings follow `HOST:CONTAINER` syntax.
- Check `ss -tulpn` before assigning sandbox ports; port `8080` is occupied on `sandbox-pi`.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment targets:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<branch>` | Specific PR to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) with workers, backed by `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev` respectively. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Ports & Ingress

| Service | Port | Ingress Route |
|---|---|---|
| EE-Kanban Prod | `:8088` | `kanban.home` → HTTPS |
| EE-Kanban Dev | `:8089` | `kanban-dev.home` |
| EE-Kanban Staging | `:8095` | `sandbox.home` |

### OpenRC Daemon Patterns (Alpine)

Diskless Alpine nodes lack `systemd`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted via the `apkovl` overlay. Key pitfalls:

- **`HOME` unset**: Background processes fail with `exit status 255`. Store deploy keys on the persistent mount and pass `-o StrictHostKeyChecking=no`.
- **`pkill -f` self-termination**: Remote `pkill` can kill its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop:

1. **Escalation**: Tasks hitting `3/3 ESCALATED` trigger classification (`project` vs `harness`).
2. **Snapshot & Branch**: `replay_gate.snapshot_project_for_rca()` freezes state; `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches, and runs `pytest -v`.
3. **Dev Replay Gate**: Syncs patched code to Dev, restarts services, loads frozen snapshot, verifies task reaches `Done`.
4. **PR & Merge**: Opens GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys prod.

### Caddy & Jinja2 Conflicts

Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.

### Pi-hole v6 `dns.hosts` Parsing

`pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as source of truth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated build, test, and deploy pipelines |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative config files |
| **NIC** | Network Interface Card — physical or virtual network adapter |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **PR** | Pull Request — a proposed code change submitted for review before merging |
| **RCA**

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:32 PM EST.*
