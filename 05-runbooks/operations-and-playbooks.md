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

**Verified connection pattern:**

```bash
ansible -i inventory.ini <group> -m ping
```

Always run this ping check before executing any new or staging playbook.

### SSH Key Management

The homelab uses a dedicated Ed25519 key (`~/.ssh/id_ed25519_homelab`) for Ansible SSH connections. When a node's IP changes, remove the stale host key entry on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Images must support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine (OpenRC) | No `systemd`; use `apk` + `community.general.apk` |
| `infra-pi-01.home` | Alpine (OpenRC) | Diskless; `apkovl` overlay persistence |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container` (which does not exist).
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` instead.
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs two instances on `infra-pi-01.home`:

| Instance | Port | Branch | Ingress |
|---|---|---|---|
| Prod | `8088` | `main` | `kanban.home` |
| Dev | `8089` | `develop` | `kanban-dev.home` |

**Deploy commands:**

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### OpenRC Service Persistence

On diskless Alpine nodes, OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence across reboots.

### Self-Healing PR Pipeline

The automated RCA (Root Cause Analysis) loop works as follows:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, and deploy `target_env=prod`.

### Common Deployment Pitfalls

- **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Fix: pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches via `subprocess.Popen(..., start_new_session=True)`.
- **`scp -r` on git-initialized directories**: Read-only `.git/objects/*` files (`0444`) cause failures on subsequent deploys. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Fix: use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Fix: strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **DNS** | Domain Name System — translates domain names (like `kanban.home`) into IP addresses |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:20 PM EST.*
