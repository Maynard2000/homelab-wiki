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

**Verified connection targets:**

| Node | OS / Role | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Local (control) |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, staging | SSH, `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | SSH, `id_ed25519_homelab` |
| `infra-pi-01.home` (`:8088`) | Alpine, EE-Kanban prod | SSH |

### SSH Key Management

All nodes authenticate via `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Alpine Linux Specifics

`appliance-pi` runs Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers on ARM64 nodes must use images that support `linux/arm64`.

### Docker Module Gotcha

The correct module is `community.docker.docker_container` — not `ansible.builtin.docker_container`. Port mappings follow `HOST:CONTAINER` syntax. Avoid port `8080` on `sandbox-pi` (`192.168.1.99`) — a `python3` service already binds it. Use `8088:80` instead, and verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new or staging node:

1. **Ping test:** `ansible -i inventory.ini <group> -m ping`
2. **Port audit:** `ss -tulpn` on the target to confirm no conflicts
3. **SSH verify:** Confirm passwordless SSH and `sudo` access

### EE-Kanban Deployment

The dual-instance CI/CD pipeline deploys to `infra-pi-01.home` with separate prod and dev planes:

| Plane | Port | Services | Ingress |
|---|---|---|---|
| Prod | `:8088` | `ee-kanban` + worker | `kanban.home` |
| Dev | `:8089` | `ee-kanban-dev` + worker | `kanban-dev.home` |

**Deploy commands** (from `~/homelab-iac`):

- **Prod:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **Specific branch:** Add `-e git_branch=fix/<branch>`

Persistence is handled via Alpine `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` all survive reboots.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies it as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes the project state, `rca_ops.run_harness_pr_pipeline()` checks out a `fix/<rca-id>` branch, patches the modular file, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR. Human review and merge to `main` triggers a prod deploy.

### Common Deployment Pitfalls

- **`scp -r` on git repos:** Fails on read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination:** The remote command string matches its own pattern. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a` strings:** Triggers Jinja2 template errors. Use `ansible -m script` or `blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format:** Output is unquoted bracketed items, not valid JSON. Strip brackets, split on commas, write back via `pihole-FTL --config`.

### Operational Runbook Structure

Runbooks are organized under `docs/` in the IaC repo. The wiki planner (`_wiki_planner.py`) watches `docs/` and generates per-node runbook stubs from `profile_infra.yaml` node definitions, ensuring every node has a corresponding operational document.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before applying a fix |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLA** | Three-Letter Ac

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:00 PM EST.*
