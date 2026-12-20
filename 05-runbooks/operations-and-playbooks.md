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

**Verified connection pattern:**

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Always run a ping test before executing new staging playbooks.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux | `apk` + OpenRC, no `systemd` |
| `infra-pi-01.home` | Alpine diskless | OpenRC, `apkovl` overlay |
| `ai-master` (`192.168.1.102`) | Control node | SSH key: `id_ed25519_homelab` |

For `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers require `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist.

### SSH Key Management

All nodes authenticate via `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a single playbook with environment targeting:

| Environment | Port | Command |
|---|---|---|
| Prod (`main`) | `8088` | `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod` |
| Dev (`develop`) | `8089` | `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev` |
| PR branch | `8089` | Add `-e git_branch=fix/<branch>` |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` + `ee-kanban-dev-worker` at `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Port Assignments & Gotchas

- **Port `8080`** on `sandbox-pi` is reserved (existing `python3` service). Use `8088` or higher.
- Docker port mappings follow `HOST:CONTAINER` syntax.
- Verify available ports with `ss -tulpn` before assigning.
- HTTP endpoint checks should use `delegate_to: localhost` to verify LAN reachability from `ai-master`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`
3. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the task reaches `Done`
4. A PR opens on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`)

### Diskless Alpine OpenRC Daemon Pattern

Interactive SSH works, but OpenRC background processes fail with `exit status 255` because `HOME` is unset. Fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no` explicitly.

### File Sync Pattern

Never use `scp -r` for git-initialized directories — read-only `.git/objects/*` files (`0444`) cause failures on subsequent deploys. Instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <dst> tar -xf - -C <dst>
```

### Caddy & Pi-hole Integration

- Pi-hole v6 `dns.hosts` format: strip `[`/`]`, split on `,`, write back via `pihole-FTL --config dns.hosts '<json_array>'`
- Caddy `{uri}` inside Ansible `-a` shell strings triggers Jinja2 errors — use `ansible.builtin.blockinfile` or `ansible -m script` instead
- Route `kanban.home` → `https://maynard-homelab.dev`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **RCA** | Root Cause Analysis — diagnosing why a failure occurred before patching |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for all node communication |
| **OpenRC** | A lightweight init system used by Alpine Linux (alternative to `systemd`) |
| **`apkovl`** | Alpine Package Overlay — a tarball preserving custom packages/configs across diskless boots |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:15 PM EST.*
