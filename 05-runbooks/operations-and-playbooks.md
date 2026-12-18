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

**Verified working pattern:** Always run `ansible -i <inventory> <group> -m ping` before executing new staging playbooks.

### SSH Key Management

The homelab SSH key is `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Quirk |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no systemd |
| `infra-pi-01.home` | Diskless Alpine; mSATA mount |

On `appliance-pi`, use `community.general.apk` and `ansible.builtin.service` (not `systemd`). On `sandbox-pi`, avoid port `8080` (already in use) and use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment targeting via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<branch>` | Specific PR to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) with workspaces on `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Ports & Ingress

| Service | Port | Ingress |
|---|---|---|
| EE-Kanban Prod | `:8088` | `kanban.home` |
| EE-Kanban Dev | `:8089` | `kanban-dev.home` |
| SSH Staging | `:8095` | `sandbox.home` |

### Self-Healing PR Pipeline

The automated RCA loop follows four stages:

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Common Deployment Gotchas

- **Diskless Alpine `HOME` issue**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.
- **`scp -r` over `.git/objects`**: Read-only `0444` files cause exit code `1`/`255`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own process. Filter with `int(p) != os.getpid()` and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Pre-Flight Checklist

Before any new playbook execution:

1. Verify `ansible_connection: ssh` in both `hosts.yml` and any `host_vars` overrides.
2. Ping the target group: `ansible -i <inventory> <group> -m ping`.
3. Check port availability on target: `ss -tulpn`.
4. Confirm SSH key is installed: `ssh-copy-id` if needed.
5. For Docker tasks, confirm image architecture matches node (ARM64 vs x86_64).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **RCA** | Root Cause Analysis — the process of identifying why a bug or failure occurred before fixing it |
| **RAG** | Retrieval-Augmented

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:00 AM EST.*
