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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to silently execute on `ai-master` instead of the intended target. Always verify with `ansible -i <inventory> <group> -m ping` before running new playbooks.

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `ansible.builtin.service` |
| `infra-pi-01` (`home:8088`) | Alpine/OpenRC | Diskless, `apkovl` persistence |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services — `systemd` modules will not work. On `sandbox-pi`, avoid port `8080` (occupied by a Python service); use `8088` for staging. Docker tasks must use `community.docker.docker_container` (not `ansible.builtin.docker_container`), and port mappings follow `HOST:CONTAINER` order.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e target_env=dev -e git_branch=fix/<br>` | Specific PR to Dev |

Prod and Dev run as separate OpenRC services (`ee-kanban` / `ee-kanban-dev`) with workspaces at `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Ports & Service Bindings

| Service | Port | Host |
|---|---|---|
| EE-Kanban Prod | `8088` | `infra-pi-01.home` |
| EE-Kanban Dev | `8089` | `infra-pi-01.home` |
| Sandbox staging | `8088` | `sandbox-pi` |
| SSH prototype | `8095` | `sandbox.home` |

Always check `ss -tulpn` before assigning new ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` using `ansible.builtin.uri`.

### OpenRC Daemon Pitfalls

Diskless Alpine nodes lack a writable `HOME` and `/.ssh/known_hosts`. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no` explicitly. For background process management, avoid `pkill -f` (self-termination risk) — instead pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.

### File Sync & Git Operations

Copying git-initialized directories via `scp -r` fails on subsequent deploys due to read-only `.git/objects/*` files (`0444`). Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.

### Self-Healing PR Pipeline

The automated RCA loop: escalated tasks trigger `worker.py` classification → snapshot frozen under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/` → `fix/<rca-id>` branch created → `pytest -v` run → patched code synced to Dev (`:8089`) → snapshot replayed → PR opened via `GITHUB_TOKEN` → human review and merge to `main` → prod deploy.

### Caddy & DNS Integration

When passing Caddy redirect rules containing `{uri}` inside Ansible shell strings, Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings. Pi-hole v6 `dns.hosts` output uses unquoted bracketed format — strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipeline |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative config files |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **RCA** | Root Cause Analysis — automated diagnosis of failed tasks triggering code fixes |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before LLM inference |
| **TLA** | Three-Letter Acronym — abbreviation like AST, CI/CD, or IaC |
| **apkovl** | Alpine Package Overlay — tarball persisting filesystem changes on diskless Alpine |
| **Flux-Resilient Standard** | Rule that mutable hardware state is never hardcoded; configs stay declarative |
| **Scout & Surgeon** | 3-tier AST editing pipeline: scout targets, draft edits, stage diffs for approval |
| **hub-and-spoke** | Architecture where one control node (`ai-master

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:12 PM EST.*
