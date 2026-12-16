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

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is deployed to all edge nodes via `ssh-copy-id`. Passwordless `sudo` and Docker access are active on sandbox nodes.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux | `apk` + OpenRC, no `systemd` |
| `infra-pi-01.home` | Alpine (diskless) | OpenRC daemons, `apkovl` overlay |

For `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers require `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments

Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` for sandbox staging. Always run `ss -tulpn` before assigning new ports.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a remote node:

```bash
ansible -i inventory.ini <group> -m ping
```

This confirms SSH connectivity and correct `ansible_connection` settings. If a host key mismatch occurs after an IP change, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### EE-Kanban Deployment

The dual-instance CI/CD pipeline deploys to `infra-pi-01.home`:

| Environment | Port | Branch | Ingress |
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

### Diskless Alpine Persistence

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. This ensures configuration survives reboots on diskless nodes.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`
3. Patched code syncs to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped `sudoers`
4. Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`)

### Common Gotchas

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own pattern. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a` strings**: Triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on commas, write back via `pihole-FTL --config dns.hosts '<json_array>'`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a failure |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant context from a knowledge base |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLA** | Three-Letter Acronym — abbreviated terms like DNS, CI/CD, etc. |
| **`apkovl`** | Alpine Package Overlay — a tarball preserving configuration on diskless Alpine installations across reboots |
| **`host_vars`** | Per-host variable files in Ansible that

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:13 AM EST.*
