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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/sandbox-pi.yml` override once silently forced playbooks to execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH with passwordless `sudo` enabled.

### Node Profiles

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, LLM host |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | EE-Kanban, diskless |
| `pihole.home` | DNS | Pi-hole v6, apkovl |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, avoid port `8080` (occupied by a `python3` service); use `8088` instead.
- On Alpine nodes, use `community.general.apk` and `ansible.builtin.service` (OpenRC, no systemd).
- Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors — use `ansible -m script` or `blockinfile` instead.

### EE-Kanban CI/CD

The `deploy-ee-kanban.yml` playbook supports dual-instance deployment:

| Command | Target |
|---|---|
| `-e target_env=prod` | `infra-pi-01.home:8088` |
| `-e target_env=dev` | `infra-pi-01.home:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Persistence is handled via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`, ensuring OpenRC scripts and `/opt/ee-kanban-runner*` survive reboots on the diskless Alpine node.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i inventory.ini <group> -m ping` before executing new playbooks.
2. **Port audit**: Run `ss -tulpn` on the target to confirm the desired port is free.
3. **Known hosts**: If an IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Common Deployment Patterns

**Container staging** (sandbox-pi): Deploy containers with `community.docker.docker_container`, delegate HTTP verification to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm LAN reachability.

**File sync to diskless nodes**: Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` rather than `scp -r`, which fails on read-only `.git/objects` files.

**Process management on Alpine**: Pass Python snippets via `stdin` (`python3 -`) that filter `int(p) != os.getpid()` to avoid `pkill -f` self-termination, and launch with `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies it as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` patches and runs `pytest -v`, then a live Dev replay gate verifies the fix before opening a GitHub PR via `GITHUB_TOKEN`.

### Pi-hole DNS Integration

Pi-hole v6 `dns.hosts` output uses unquoted bracketed format. Parse by stripping `[`/`]`, splitting on `,`, and writing back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth for DNS entries.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **DNS** | Domain Name System — translates hostnames to IP addresses; Pi-hole acts as a network-wide DNS sinkhole |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **LLM** | Large Language Model — AI model used for automated root-cause analysis and code patching in the self-healing pipeline |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces systemd) |
| **PR** | Pull Request — a proposed code change submitted for review before merging |
| **RCA** | Root Cause Analysis — the process of identifying why a task failed, triggering automated fix pipelines |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; the mandatory Ansible connection method |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like DNS, PR, or AST |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:12 PM EST.*
