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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/` override file once silently forced `ansible_connection: local`, causing playbooks to execute on `ai-master` instead of the intended target.

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is the canonical homelab key, deployed via `ssh-copy-id` to all managed nodes. Passwordless `sudo` is active on sandbox and appliance nodes.

### Node Inventory

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | DNS + apkovl persistence |
| `orin-nano` | AST contract mapping |
| `z170n` | Scout target slices |
| `agx-orin` | Draft verified edits |

### Module & Package Conventions

- **ARM64 nodes** (`sandbox-pi`): Always verify container images support `linux/arm64` before deploying.
- **Alpine nodes** (`appliance-pi`, `infra-pi-01`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. Alpine has no `systemd` — it uses OpenRC and busybox userland.
- **Docker tasks**: Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which is invalid). Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification**: Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

### Port Reservations

| Port | Status on Node |
|---|---|
| `8080` | Occupied on `sandbox-pi` — do not use |
| `8088` | EE-Kanban prod (`infra-pi-01`) |
| `8089` | EE-Kanban dev (`infra-pi-01`) |
| `8095` | SSH prototype staging (`sandbox`) |

Always run `ss -tulpn` on a target before assigning new ports.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `ai-master`:

```bash
ansible-playbook -i inventory.ini <playbook>.yml
```

For EE-Kanban specifically, environment targeting is parameterized:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Verification

Before running any new staging playbook, always ping the target:

```bash
ansible -i inventory.ini <group> -m ping
```

This catches connection issues, stale `host_vars`, and SSH key problems before destructive tasks execute.

### SSH Host Key Changes

When a node's IP changes or its host key rotates, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (which updates `inventory.json`), and commit with `git_sync`.

### EE-Kanban CI/CD & Self-Healing

The EE-Kanban deployment uses a dual-instance architecture on `infra-pi-01.home`:

- **Prod plane** (`:8088`): OpenRC services `ee-kanban` + `ee-kanban-worker`, workspace `/mnt/telemetry-data/kanban`, ingress `kanban.home`.
- **Dev plane** (`:8089`): OpenRC services `ee-kanban-dev` + `ee-kanban-dev-worker`, workspace `/mnt/telemetry-data/kanban-dev`, ingress `kanban-dev.home`.

Persistence is handled via `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` all survive reboots.

The self-healing pipeline triggers on `3/3 ESCALATED` tasks: `worker.py` classifies the bug, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` patches and runs `pytest -v`, then replays against the live dev instance. A PR is opened on GitHub for human review and merge.

### Known Gotchas

- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **`scp -r` on git repos**: Read-only `.git/objects/*` files (`0444`) cause failures on subsequent deploys. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill` can match its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.host

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:51 PM EST.*
