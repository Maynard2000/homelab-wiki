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

SSH keys use the dedicated homelab identity at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Images must support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux | `apk` + OpenRC, no `systemd` |
| `infra-pi-01.home` | Alpine (diskless) | OpenRC daemons, `apkovl` overlay |

For Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers require `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments

Port `8080` on `sandbox-pi` is reserved by an existing `python3` service. Sandbox staging uses port `8088`. EE-Kanban prod runs on `infra-pi-01.home:8088`, dev on `:8089`, and SSH prototype staging on `sandbox.home:8095`. Always check `ss -tulpn` before assigning new ports.

## Deployment & Wiring

### Running Playbooks

Always verify connectivity before executing:

```bash
ansible -i inventory.ini <group> -m ping
```

For EE-Kanban deployments:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Service Management (Alpine/OpenRC)

Diskless Alpine nodes (`infra-pi-01`) persist OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Background daemons require explicit `HOME` and writable `known_hosts` — store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/`).

### Known Gotchas

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote command strings can match their own process. Use a Python snippet with `os.getpid()` filtering and `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a`**: Triggers Jinja2 template errors. Use `ansible.builtin.blockinfile` or `ansible -m script` instead.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format, not valid JSON. Strip brackets, split on commas, write back via `pihole-FTL --config`.

### SSH Key Rotation

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing systems via declarative config files rather than manual setup |
| **RCA** | Root Cause Analysis — systematic investigation into why a failure occurred |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **apkovl** | Alpine Package Overlay — a tarball persisting filesystem changes on diskless Alpine installs |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **Hub-and-spoke** | Architecture where one central node (hub) controls and pushes config to multiple edge nodes (spokes) |
| **Flux-Resilient** | Design principle: never hardcode mutable hardware facts; detect them at runtime |
| **Scout & Surgeon** | Multi-node AST editing pipeline: scout code on one node, draft edits on another, apply after approval |
| **host_vars** | Per-host variable files in Ansible that override group-level settings (precedence gotcha) |
| **delegate_to** | Ansible directive to run a task on a different host than the current play target |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:35 PM EST.*
