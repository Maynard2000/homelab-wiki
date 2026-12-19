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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to silently execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless; `apkovl` overlay on `pihole.home` |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses `8088:80` instead. Always run `ss -tulpn` before assigning new ports. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost`.

### EE-Kanban Dual-Instance Architecture

The `deploy-ee-kanban.yml` playbook manages two planes on `infra-pi-01.home`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + `ee-kanban-worker` |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + `ee-kanban-dev-worker` |

Workspaces are `/mnt/telemetry-data/kanban` (prod) and `/mnt/telemetry-data/kanban-dev` (dev). Ingress routes `kanban.home` and `kanban-dev.home` through Caddy to `https://maynard-homelab.dev`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `~/homelab-iac`:

```bash
# EE-Kanban Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# EE-Kanban Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Verification

Before running any new staging playbook, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated RCA (Root Cause Analysis) loop:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Known Gotchas

- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **`scp -r` on git-initialized dirs**: Read-only `.git/objects/*` (`0444`) cause failures. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote command strings matching the pattern kill their own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipelines |
| **CICD** | Same as CI/CD; shorthand without slashes |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:11 AM EST.*
