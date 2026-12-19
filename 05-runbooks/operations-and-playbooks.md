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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` with passwordless `sudo` enabled on managed nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | Use `community.general.apk`, no systemd |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless; persist via `apkovl` overlay |

On `sandbox-pi`, port `8080` is occupied by an existing `python3` service. Use `8088` or higher for sandbox staging. Always check `ss -tulpn` before assigning ports. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`), and port mappings follow `HOST:CONTAINER` order.

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

Deployment commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence across diskless boots.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a staging node, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This catches stale `host_vars`, wrong connection methods, and SSH key issues before destructive tasks execute.

### Self-Healing PR Pipeline (EE-Kanban)

When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`
3. Patched code syncs to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`
4. Frozen snapshot loads into Dev; verifies the failing task reaches `Done`
5. PR opens on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`)

### Common Deployment Gotchas

- **Diskless Alpine `HOME` issue**: OpenRC background processes fail with exit `255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures on re-deploy. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own pattern. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### HTTP Verification Pattern

Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` in playbooks, ensuring end-to-end LAN reachability rather than just local binding.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipeline |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **NIC** | Network Interface Card — physical or virtual network adapter |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces systemd) |
| **PR** | Pull Request — proposed code change awaiting review and merge |
| **RCA** | Root Cause Analysis — systematic investigation of a failure's origin |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for Ans

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:27 PM EST.*
