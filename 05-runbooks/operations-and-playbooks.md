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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/sandbox-pi.yml` file once overrode the group-level setting, causing playbooks to execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Profiles

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, ARM64 |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, Docker staging |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC, `apk` |
| `infra-pi-01.home` | Alpine diskless, EE-Kanban |
| `pihole.home` | Pi-hole DNS, `apkovl` host |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- On Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` or higher.
- Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors; use `ansible -m script` or `blockinfile` instead.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Prod runs on `infra-pi-01.home:8088` with workspace `/mnt/telemetry-data/kanban`. Dev runs on `infra-pi-01.home:8089` with workspace `/mnt/telemetry-data/kanban-dev`. Both use OpenRC services (`ee-kanban` / `ee-kanban-dev`) and persist via `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
2. **Port audit**: Run `ss -tulpn` on the target to confirm the desired port is free.
3. **SSH reachability**: Verify `ssh maynard@<host>` works without password prompts.
4. **Architecture check**: On `sandbox-pi` (`192.168.1.99`), confirm container images support `linux/arm64`.

### Self-Healing PR Pipeline (EE-Kanban)

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs:

1. `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the file, runs `pytest -v`.
3. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the task reaches `Done`.
4. A PR opens on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys prod.

### Diskless Alpine Considerations

On diskless Alpine nodes, OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no` explicitly.

When copying git-initialized directories, avoid `scp -r` (fails on read-only `.git/objects/*` with mode `0444`). Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.

### Pi-hole v6 `dns.hosts` Format

`pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing and analysis. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **Jinja2** | Python templating engine used by Ans

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:44 PM EST.*
