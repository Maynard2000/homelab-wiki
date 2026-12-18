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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | Use `community.general.apk`, no systemd |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless; persist via `apkovl` overlay |

### Docker & Port Rules

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Port mappings follow `HOST:CONTAINER` order.
- Port `8080` is reserved on `sandbox-pi` — use `8088` or higher.
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a single playbook with environment targeting:

| Environment | Command | Port |
|---|---|---|
| Prod (`main`) | `-e target_env=prod` | `8088` |
| Dev (`develop`) | `-e target_env=dev` | `8089` |
| PR branch | `-e git_branch=fix/<branch>` | `8089` |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) with worker daemons on `infra-pi-01.home`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checklist

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` before any playbook run.
2. **Port audit**: `ss -tulpn` on target to confirm no conflicts.
3. **SSH reachability**: Confirm `ssh maynard@<host>` works without password prompt.
4. **Inventory integrity**: No stale `host_vars` overrides; `ansible_connection: ssh` confirmed.

### Common Deployment Patterns

**Standard playbook execution:**
```bash
ansible-playbook -i inventory.ini <playbook>.yml
```

**EE-Kanban with environment targeting:**
```bash
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
```

**File streaming (avoids `.git` permission issues):**
```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Alpine/OpenRC Service Management

On diskless Alpine nodes, services are managed via OpenRC (not systemd). The `ansible.builtin.service` module handles start/enable. OpenRC scripts, `/opt/` application directories, and `/etc/sudoers.d/` entries are persisted into the `apkovl` overlay tarball so they survive reboots on diskless hardware.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state.
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the file, runs `pytest -v`.
3. Patched code syncs to Dev (`:8089`), restarts services, replays the frozen snapshot.
4. Opens a GitHub PR via `GITHUB_TOKEN` for human review and merge.

### Pi-hole DNS Configuration

Pi-hole v6 uses `dns.hosts` in a non-JSON format. The `pihole.yml` playbook is the source of truth. When parsing `pihole-FTL --config dns.hosts` output, strip brackets and split on commas — do not pass raw output to `json.loads()`.

### Caddy Redirect Rules

Avoid passing `{uri}` inside `ansible -m shell -a` strings — Jinja2 will interpret it as a template variable. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **NIC** | Network Interface Card — physical or virtual network hardware (e.g., `enp9s0`) |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **PR** | Pull Request — a proposed code change submitted for review before merging |
| **RCA** | Root Cause Analysis — systematic investigation into why a failure occurred |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLA** | Three-Letter Acronym — abbreviation formed from initial letters of each word |
| **apkovl** | Alpine Package Overlay — a tarball preserving custom files across diskless Alpine reboots |
| **hub-and-spoke** | Architecture where one central node (hub) controls and configures all others (spokes) |
| **Flux-Resilient Standard** | Rule that mutable

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:46 AM EST.*
