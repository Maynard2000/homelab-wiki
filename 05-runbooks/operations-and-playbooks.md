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

| Host | OS / Role | SSH Key |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | — |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, staging | `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | `id_ed25519_homelab` |
| `infra-pi-01.home` | Alpine, EE-Kanban prod/dev | `id_ed25519` |

### Module & Package Gotchas

- **Docker module**: Always use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.
- **Alpine packages**: Use `community.general.apk` for Alpine nodes; pair with `ansible.builtin.service` for OpenRC service management.
- **Port mappings**: Docker port syntax is `HOST:CONTAINER`. Avoid port `8080` on `sandbox-pi` (already bound by a Python service); use `8088` instead.
- **ARM64 images**: Always verify container images support `linux/arm64` before deploying to `sandbox-pi`.

### `profile_infra.yaml`

This file declares node roles and intended services. It is parsed by `_wiki_planner.py` to auto-generate per-host wiki stubs. The file must remain free of hardware-specific values — treat it as a logical manifest, not a hardware inventory.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e target_env=dev -e git_branch=fix/<branch>` | PR branch to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` + `ee-kanban-dev-worker` at `/mnt/telemetry-data/kanban-dev`. Persistence is achieved by committing OpenRC scripts and config into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Pre-Flight Checks

Before running any playbook against a new node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: Run `ss -tulpn` on the target to identify occupied ports.
3. **Host vars audit**: Check for stale `host_vars/` files that override `ansible_connection`.
4. **Known hosts**: If an IP has changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes`.

### Service Bring-Up Patterns

For diskless Alpine nodes, OpenRC background processes require explicit `HOME` and writable `known_hosts`. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking=no` in daemon contexts. When streaming project files, use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` collisions.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: tasks hitting `3/3 ESCALATED` trigger snapshot capture, branch creation (`fix/<rca-id>`), pytest validation, live Dev replay on `:8089`, and GitHub PR creation via `GITHUB_TOKEN`. Human review and merge to `main` completes the cycle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **RCA** | Root Cause Analysis — systematic investigation into why a task or service failed. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`). |
| **`apkovl`** | Alpine Package Overlay — a tarball preserving custom packages and config across diskless Alpine reboots. |
| **`host_vars`** | Per-host variable files in Ansible that override group-level and play-level settings. |
| **`delegate_to`** | Ansible directive that runs a task on a different host than the current play target. |
| **Flux-Resilient Standard** | Homelab rule: never hardcode mutable hardware identifiers in config; keep manifests logical and portable. |
| **Scout & Surgeon** | A 3-tier AST editing pipeline: scout targets, draft edits, stage diffs for human approval. |
| **`community.docker`** | The Ansible Galaxy collection providing Docker modules (not `ansible.builtin`). |
| **`community.general.apk`** | Ansible Galaxy module for managing Alpine Linux packages via `apk`. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:43 PM EST.*
