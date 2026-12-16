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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file can silently override `hosts.yml` and cause playbooks to execute on `ai-master` instead of the intended target.

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is deployed to all managed nodes via `ssh-copy-id`. Passwordless `sudo` is configured on sandbox and appliance nodes.

### Node Inventory

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, LLM runner |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, EE-Kanban |
| `orin-nano` | AST scout | Contract mapping |
| `z170n` | AST scout | Target slicing |
| `agx-orin` | AST surgeon | Edit drafting |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, avoid port `8080` (occupied by a `python3` service). Use `8088` for staging.
- On Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services.
- Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors — use `ansible.builtin.blockinfile` or `ansible -m script` instead.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment targeting via extra vars:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Prod runs on `infra-pi-01.home:8088` with workspace `/mnt/telemetry-data/kanban`. Dev runs on `infra-pi-01.home:8089` with workspace `/mnt/telemetry-data/kanban-dev`. Both use OpenRC services (`ee-kanban` / `ee-kanban-dev`) and persist via `apkovl` overlays committed on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing any new playbook.
2. **Port audit**: Run `ss -tulpn` on the target to confirm the desired port is free.
3. **Host key rotation**: If a node's IP changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Diskless Alpine Persistence

On diskless Alpine nodes, OpenRC scripts, `/opt/` binaries, and `/etc/sudoers.d/` entries are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. This ensures state survives reboots. Deploy keys for background daemons are stored on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) with `StrictHostKeyChecking` disabled for OpenRC contexts where `HOME` is unset.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop:

1. Task hits `3/3 ESCALATED` → `worker.py` classifies as `project` vs `harness` bug.
2. For harness bugs: `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, replays the frozen snapshot, and verifies the task reaches `Done`.
5. Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews and merges to `main`, then deploys prod.

### File Transfer Pattern

For deploying git-initialized project directories, avoid `scp -r` (fails on read-only `.git/objects/*` with mode `0444`). Use:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Pi-hole DNS Integration

Pi-hole v6 `dns.hosts` output is unquoted bracketed format that breaks `json.loads()`. The fix: strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. The `playbooks/pihole.yml` playbook remains the source of truth for DNS entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipelines |
| **DIMM** | Dual In-line Memory Module — a physical

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:51 AM EST.*
