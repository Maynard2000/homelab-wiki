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
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge appliance | Alpine Linux (OpenRC) |
| `infra-pi-01.home` | Prod/Dev services | Alpine, diskless |
| `pihole.home` | DNS + overlay host | Pi-hole v6, apkovl |

SSH key: `/home/maynard/.ssh/id_ed25519_homelab` is deployed to all targets via `ssh-copy-id`. Passwordless `sudo` is active on sandbox and appliance nodes.

### Module Selection

- **Alpine Linux nodes** (`appliance-pi`, `infra-pi-01`): use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` exists on these nodes.
- **Docker containers**: always use `community.docker.docker_container` — `ansible.builtin.docker_container` is invalid.
- **Port mappings**: Docker port syntax is `HOST:CONTAINER`. Avoid port `8080` on `sandbox-pi` (occupied by a `python3` service); use `8088` instead.

### `profile_infra.yaml`

This file declares node roles and intended services. It is parsed by `lab-runner/tools/_wiki_planner.py` to generate per-node wiki stubs. The file must remain free of hardware-specific values per the Flux-Resilient standard.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new or modified target:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: Run `ss -tulpn` on the target to verify no port conflicts.
3. **Known hosts**: If a node's IP changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### EE-Kanban Deployment

The `deploy-ee-kanban.yml` playbook supports dual-instance deployment via extra vars:

| Command | Target |
|---|---|
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod` | Prod (`:8088`) |
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev` | Dev (`:8089`) |
| `... -e target_env=dev -e git_branch=fix/<branch>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` on `infra-pi-01.home:8088`. Dev runs `ee-kanban-dev` + `ee-kanban-dev-worker` on `:8089`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Diskless Alpine Gotchas

- **`HOME` unset in OpenRC**: Background processes fail with `exit status 255`. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` overwrites**: Read-only `.git/objects/*` files (`0444`) cause `scp` to fail on re-deploy. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own process. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.

### Pi-hole v6 `dns.hosts` Format

`pihole-FTL --config dns.hosts` prints unquoted bracketed items, breaking `json.loads()`. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

### Caddy & Ansible Shell Strings

Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **RCA** | Root Cause Analysis — systematic investigation into why a failure occurred |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant document context |
| **TLA** | Three-Letter Acronym — abbreviations formed from initial letters of each word |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **apkovl** | Alpine Package Overlay — a tarball preserving customizations on diskless Alpine installations |
| **apkov

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:10 PM EST.*
