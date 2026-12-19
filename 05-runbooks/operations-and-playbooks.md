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

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Alpine Linux Considerations

Alpine nodes (`appliance-pi`, `infra-pi-01`) use `apk` + OpenRC with no `systemd` and a busybox userland. Playbooks targeting these nodes must use `community.general.apk` for package management and `ansible.builtin.service` for service control. Docker containers on ARM64 nodes require images that explicitly support `linux/arm64`.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod (`:8088`) |
| `-e target_env=dev` | Dev (`:8089`) |
| `-e git_branch=fix/<br>` | PR branch to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this on `:8089` with `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Port Assignments & Gotchas

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Use `8088` for sandbox staging. Always check `ss -tulpn` before assigning new ports. Docker port mappings follow `HOST:CONTAINER` syntax and must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a target, always verify connectivity:

```bash
ansible -i inventory.ini <group> -m ping
```

This catches stale `host_vars`, SSH key issues, and connection overrides before they cause silent misfires.

### Scout & Surgeon Workflow

For code or UI edits across the cluster, invoke `scout_and_surgery(repo="...", task="<spec>")`. The pipeline never writes directly to disk — it stages a unified diff and requires explicit human approval (`Approve & Apply Patch`) before any file is modified.

### EE-Kanban Self-Healing Pipeline

1. **Escalation**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot & Branch**: `replay_gate.snapshot_project_for_rca()` freezes state; `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches, and runs `pytest -v`.
3. **Live Dev Replay**: Patched code syncs to `/opt/ee-kanban-runner-dev`, services restart via scoped `sudoers`, frozen snapshot loads into Dev, and the previously failing task is verified.
4. **PR & Merge**: Opens GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Common Deployment Pitfalls

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own process. Filter with `int(p) != os.getpid()` and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and releasing code |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick; its count/size is mutable hardware state |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **NIC** | Network Interface Card — the hardware providing network connectivity; interface names vary by kernel |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **PR** | Pull Request — a proposal to merge code changes, reviewed before integration |
| **RCA** | Root Cause Analysis — the process of identifying why a bug or failure occurred |
| **SSH

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:19 PM EST.*
