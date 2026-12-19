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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/` override silently re-routes playbooks to execute locally on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Reference

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` | EE-Kanban prod/dev host |
| `pihole.home` | DNS + `apkovl` persistence |

### Platform-Specific Module Rules

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` is available.
- **ARM64 Raspberry Pi** (`sandbox-pi`): Always verify container images support `linux/arm64`. Use `community.docker.docker_container` (not the invalid `ansible.builtin.docker_container`).
- **Docker port mappings**: Always `HOST:CONTAINER` format. Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088:80` for sandbox staging.

### EE-Kanban Dual-Instance CI/CD

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e target_env=dev -e git_branch=fix/<branch>` | Specific PR to Dev |

Prod and Dev run as separate OpenRC services (`ee-kanban` / `ee-kanban-dev`) with independent workspaces under `/mnt/telemetry-data/`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

The self-healing PR pipeline: escalated tasks trigger RCA snapshots, automated `fix/*` branches are created with `pytest` validation, patched code is replayed against the Dev instance, and a GitHub PR is opened for human review and merge.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
2. **Port audit**: Run `ss -tulpn` on the target to confirm the desired port is free.
3. **SSH reachability**: Verify `ssh maynard@<host>` works without password prompt.
4. **HTTP verification**: Delegate endpoint checks to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm LAN reachability.

### Known Deployment Gotchas

- **`scp -r` on git repos**: Overwriting read-only `.git/objects/*` (`0444`) fails. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` matches its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with `exit status 255`. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `-o StrictHostKeyChecking` options.

### Operational Runbook Structure

Runbooks are organized under `docs/` in the IaC repo and indexed by `_wiki_planner.py` for automated discovery. Each runbook covers a specific service bringup or operational procedure. The `iac_gate.py` module validates inventory consistency before playbook execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before applying a fix |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground an AI response in real data |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like "DNS" or "SSH" |
| **OpenRC** | A service manager used by Alpine Linux as a lightweight alternative to `systemd` |
| **`apkovl`** | Alpine Package Overlay — a tarball that persists custom packages and configs on diskless Alpine installs |
| **`host_vars`** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:42 PM EST.*
