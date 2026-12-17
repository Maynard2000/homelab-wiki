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

| Node | Role / OS | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ubuntu | Local (control) |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, staging | SSH, `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | SSH, `id_ed25519_homelab` |
| `infra-pi-01.home` (`:8088`) | EE-Kanban prod | SSH |

SSH keys are stored at `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. If a host key changes (e.g., after a reinstall), run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` and commit with `git_sync`.

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container` (the latter does not exist).
- Docker port mappings follow `HOST:CONTAINER` order.
- On Alpine (`appliance-pi`), use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services — there is no `systemd`.
- Avoid port `8080` on `sandbox-pi` (`192.168.1.99`); a `python3` service already binds it. Use `8088` or higher.
- Check `ss -tulpn` before assigning sandbox ports.

### `profile_infra.yaml`

This file declares node roles and intended services. It is parsed by `_wiki_planner.py` to generate per-node wiki stubs. The structure supports both dict-keyed (`nodes: {hostname: meta}`) and list-based (`nodes: [{hostname: ..., ...}]`) formats.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a single playbook with environment targeting:

| Command | Target |
|---|---|
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod` | Prod (`:8088`) |
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev` | Dev (`:8089`) |
| `... -e git_branch=fix/<branch>` | Specific PR to Dev |

**Prod plane** runs OpenRC services `ee-kanban` + `ee-kanban-worker` on `infra-pi-01.home:8088`, workspace `/mnt/telemetry-data/kanban`. **Dev plane** runs `ee-kanban-dev` + `ee-kanban-dev-worker` on `:8089`, workspace `/mnt/telemetry-data/kanban-dev`. Persistence is handled via `infra-pi-01.apkovl.tar.gz` on `pihole.home`, which captures OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the relevant module, runs `pytest -v`, syncs to Dev, restarts services via scoped `sudoers`, replays the frozen snapshot, and opens a GitHub PR using `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Operational Lessons

- **Diskless Alpine `HOME` issue**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git` dirs**: Read-only `.git/objects/*` files (`0444`) cause `scp` to fail on re-deploy. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own process. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 template syntax conflicts with Caddy's `{uri}`. Use `ansible -m script` or `blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Pre-Flight Checklist

1. Verify `ansible_connection` is `ssh` in both `hosts.yml` and any `host_vars` files.
2. Run `ansible -i <inventory> <group> -m ping` before any new playbook.
3. Confirm SSH key is installed: `ssh-copy-id -i ~/.ssh/id_ed25519_homelab.pub maynard@<target>`.
4. Check port availability with `ss -tulpn` on the target.
5

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:05 AM EST.*
