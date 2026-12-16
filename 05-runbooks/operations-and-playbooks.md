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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced `ansible_connection: local`, causing playbooks to execute on `ai-master` instead of the intended target.

**Verified node connections:**

| Node | OS / Notes |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, Docker, SSH |
| `appliance-pi` (`192.168.1.167`) | Alpine, `apk` + OpenRC |
| `ai-master` (`192.168.1.102`) | Control node, SSH key |

SSH key used across the cluster: `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes.

### Platform-Specific Module Rules

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` exists.
- **Docker containers**: Always use `community.docker.docker_container` — `ansible.builtin.docker_container` is invalid. Port mappings follow `HOST:CONTAINER` syntax.
- **Port `8080`** is reserved on `sandbox-pi` (`192.168.1.99`) by an existing `python3` service. Use `8088` or higher for sandbox staging.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod and Dev planes run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) on `infra-pi-01.home`, backed by persistent workspaces at `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness` bugs. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` patches the code on a `fix/<rca-id>` branch, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR for human review and merge.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i inventory.ini <group> -m ping` before executing any new playbook.
2. **Port audit**: Run `ss -tulpn` on the target to confirm the desired port is free before assigning container or service bindings.
3. **Known hosts**: If a node's IP changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Common Deployment Patterns

**Tar-streaming for git-initialized directories** (avoids `.git/objects` permission errors):

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

**HTTP endpoint verification** from the control node:

```yaml
- name: Verify service reachable
  ansible.builtin.uri:
    url: "http://{{ target_ip }}:{{ port }}"
  delegate_to: localhost
```

**Caddy redirect rules**: Never pass `{uri}` inside `ansible -m shell -a` strings — Jinja2 will conflict. Use `ansible.builtin.blockinfile` or `ansible -m script` instead.

### Operational Gotchas

- **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Fix: pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed text, not JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **Diskless Alpine `HOME`**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | Open-source automation tool that configures remote systems over SSH using YAML playbooks — no agent required on targets. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used by Scout & Surgeon to parse, locate, and safely edit code slices. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick; its count/size is mutable hardware state and must not be hardcoded. |
| **GPU** | Graphics Processing Unit — specialized processor for parallel workloads; model varies across nodes. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **Jinja2** | Templating engine used by Ansible (`{{ variable }}` syntax); conflicts with literal `{uri}` in shell strings. |
| **JSON

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:59 PM EST.*
