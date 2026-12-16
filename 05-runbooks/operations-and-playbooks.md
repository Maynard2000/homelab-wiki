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

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine/OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are provisioned on sandbox nodes. Always verify connectivity with `ansible -i inventory.ini <group> -m ping` before running playbooks.

### Alpine & ARM64 Specifics

Alpine Linux nodes (`appliance-pi`, `infra-pi-01`) use `apk` + OpenRC — no `systemd`, busybox userland. Use `community.general.apk` for packages and `ansible.builtin.service` for service management. ARM64 Raspberry Pis require container images that support `linux/arm64`. Docker modules must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment targeting via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | `infra-pi-01.home:8088` |
| `-e target_env=dev` | `infra-pi-01.home:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` services and workspace `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Ports & Network Routing

| Service | Port | Ingress |
|---|---|---|
| EE-Kanban Prod | `8088` | `kanban.home` |
| EE-Kanban Dev | `8089` | `kanban-dev.home` |
| Sandbox staging | `8088` | (avoid `8080`) |

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Always check `ss -tulpn` before assigning sandbox ports. Docker port mappings follow `HOST:CONTAINER` syntax.

### Self-Healing PR Pipeline

The EE-Kanban CI/CD loop automates bug resolution:

1. **Escalation**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot & Branch**: `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. A `fix/<rca-id>` branch is created.
3. **Dev Replay Gate**: Patched code syncs to `/opt/ee-kanban-runner-dev`, services restart via scoped `sudoers`, and the frozen snapshot replays to verify the fix.
4. **PR & Merge**: Opens GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys prod.

### Known Gotchas

- **Diskless Alpine `HOME`**: OpenRC background processes fail with `exit status 255` if `HOME` is unset. Store deploy keys on persistent mounts and pass explicit `-o StrictHostKeyChecking` flags.
- **`scp -r` on `.git` dirs**: Read-only `.git/objects/*` files cause exit code `1`/`255`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill -f` matches its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 template syntax errors occur. Use `ansible -m script` or `blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### SSH Key Rotation

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative files rather than manual setup |
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated build, test, and deploy pipelines |
| **PR** | Pull Request — a proposed code change submitted for review before merging |
| **RCA** | Root Cause Analysis — systematic investigation into why a bug occurred |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:06 PM EST.*
