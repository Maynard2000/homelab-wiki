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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to execute locally on `ai-master` instead of reaching `sandbox-pi` (`192.168.1.99`).

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless SSH and `sudo` are configured on sandbox and appliance nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `apk` + `ansible.builtin.service` |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless; persist via `apkovl` overlay |

### Module Gotchas

- Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` (occupied by a `python3` service); use `8088` instead.
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a single playbook with environment targeting:

| Command | Target |
|---|---|
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod` | Prod (`:8088`) |
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev` | Dev (`:8089`) |
| `... -e git_branch=fix/<branch>` | Specific PR to Dev |

Prod runs `ee-kanban` + `ee-kanban-worker` on `infra-pi-01.home:8088` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this on `:8089` with workspace `/mnt/telemetry-data/kanban-dev`. OpenRC scripts and sudoers rules are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, syncs to Dev, replays the frozen snapshot, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

## Deployment & Wiring

### Ports & Ingress

| Service | Port | Ingress Route |
|---|---|---|
| EE-Kanban Prod | `8088` | `kanban.home` → HTTPS |
| EE-Kanban Dev | `8089` | `kanban-dev.home` → HTTPS |
| EE-Kanban Staging | `8095` | `sandbox.home` (SSH proto) |

### Diskless Alpine Persistence

On `infra-pi-01`, all OpenRC service definitions, `/opt/ee-kanban-runner*` directories, and `/etc/sudoers.d/ee-kanban-dev` are packed into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. This overlay survives reboots on diskless hardware.

### Common Deployment Pitfalls

1. **`scp -r` on git-initialized directories** fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
2. **`pkill -f` self-termination**: the remote command string matches its own process. Fix: pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
3. **Caddy `{uri}` in Ansible `-a` strings** triggers Jinja2 template errors. Fix: use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline shell strings.
4. **Pi-hole v6 `dns.hosts` format**: output is unquoted bracketed text, not valid JSON. Fix: strip brackets, split on commas, write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Pre-Flight Checklist

Before running any new playbook against a staging node:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and correct `ansible_connection` resolution before any state-changing tasks execute.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`) |
|

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:44 PM EST.*
