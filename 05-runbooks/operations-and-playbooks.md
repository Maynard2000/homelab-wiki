# Ansible Deployment & Operational Runbooks

## Purpose & Architecture

Ansible serves as the primary configuration management and deployment engine for the homelab cluster. Playbooks live in `~/homelab-iac/playbooks/` and target nodes defined in `~/homelab-iac/inventory.ini`. The architecture follows a hub-and-spoke model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing configurations over SSH to edge nodes running diverse operating systems — from ARM64 Raspberry Pis to Alpine Linux appliances.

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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote hosts. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` once silently overrode `hosts.yml` and ran playbooks on `ai-master` instead of the target.

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is deployed to all edge nodes via `ssh-copy-id`. Passwordless `sudo` and Docker access are active on sandbox nodes.

### Node Reference

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC, no systemd |
| `infra-pi-01.home` (`:8088`/`:8089`) | EE-Kanban prod & dev planes |

### Docker & Port Conventions

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` instead.
- Verify open ports with `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint checks delegate to `localhost` (`ai-master`) via `delegate_to: localhost`.

### Alpine Linux (OpenRC) Nodes

`appliance-pi` runs Alpine with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Diskless Alpine nodes persist overlays via `apkovl` archives (e.g., `infra-pi-01.apkovl.tar.gz` on `pihole.home`).

## Deployment & Wiring

### EE-Kanban CI/CD Deployment

The EE-Kanban system runs a dual-instance architecture on `infra-pi-01.home`:

| Instance | Port | Workspace |
|---|---|---|
| Prod (`main` branch) | `:8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop` branch) | `:8089` | `/mnt/telemetry-data/kanban-dev` |

**Deploy commands** (run from `~/homelab-iac`):

```bash
# Deploy Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

**Headless daemon prerequisite**: Save LLM settings in the UI at least once so `config.json` exists on disk, then toggle **Daemon: ON** to set `runner_active: true` in `.board_state.json`.

### Self-Healing PR Pipeline

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge**: Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Operational Gotchas

- **Diskless Alpine `HOME` issue**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures on re-deploy. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill` can match its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Pre-Flight Checklist

1. Verify SSH: `ansible -i inventory.ini <group> -m ping`
2. Confirm `ansible_connection` is `ssh` (not `local`) on remote hosts.
3. Check `host_vars/` for stale overrides.
4. Run `ss -tulpn` on target to confirm port availability.
5. Validate container image architecture (`linux/arm64` for Pi nodes).

## Learning Corner: Acronyms (TLAs)

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:06 PM EST.*
