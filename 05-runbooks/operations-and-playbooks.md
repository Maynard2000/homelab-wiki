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

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is deployed to all targets via `ssh-copy-id`. Passwordless `sudo` and Docker access are active on sandbox nodes.

### Module Selection

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Use `community.general.apk` for Alpine package management.
- Use `ansible.builtin.service` for OpenRC service control on Alpine nodes.
- Docker port mappings follow `HOST:CONTAINER` order.

### Port Reservations

Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` for sandbox staging. Always run `ss -tulpn` before assigning new ports.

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

Prod runs on `infra-pi-01.home:8088` with workspace `/mnt/telemetry-data/kanban`. Dev runs on `infra-pi-01.home:8089` with workspace `/mnt/telemetry-data/kanban-dev`. Both use OpenRC services (`ee-kanban` + worker, `ee-kanban-dev` + worker). Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
2. **Port audit**: Run `ss -tulpn` on target to confirm no conflicts.
3. **Known hosts**: If IP changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Self-Healing PR Pipeline (EE-Kanban)

1. Task hits `3/3 ESCALATED` → `worker.py` classifies `project` vs `harness` bug.
2. For harness bugs: `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches modular file, runs `pytest -v`.
4. Syncs to Dev (`:8089`), restarts services via scoped `sudoers`, replays frozen snapshot, verifies task reaches `Done`.
5. Opens PR via `GITHUB_TOKEN` (`/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews and merges to `main`, then deploys prod.

### Alpine Diskless Gotchas

- OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`.
- Copying git-initialized directories via `scp -r` fails on subsequent deploys due to read-only `.git/objects/*` (`0444`). Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- `pkill -f` in remote SSH commands can self-terminate the shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.

### Caddy & Pi-hole Integration

- Passing `{uri}` inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- Pi-hole v6 `dns.hosts` format: strip `[`/`]`, split on `,`, write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as source of truth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipeline |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative config files |
| **NIC** | Network Interface Card — hardware network adapter (e.g., `enp9s0`) |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces `systemd

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:32 PM EST.*
