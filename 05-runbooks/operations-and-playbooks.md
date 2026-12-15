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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/` override file once silently forced `ansible_connection: local`, causing playbooks to execute on `ai-master` instead of the intended target.

**Verified working pattern:** Always run `ansible -i <inventory> <group> -m ping` before executing any new or staging playbook.

SSH key used across the cluster: `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node-Specific Constraints

| Node | OS / Quirk | Package Mgr |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | `apt` |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC | `apk` |
| `infra-pi-01.home` | Alpine, diskless | `apk` |

- **`sandbox-pi`**: Always verify container images support `linux/arm64`. Port `8080` is occupied by an existing `python3` service — use `8088` or higher for staging.
- **`appliance-pi`**: Uses `community.general.apk` and `ansible.builtin.service` (no `systemd`). Busybox userland.
- **`infra-pi-01.home`**: Diskless Alpine with OpenRC. `HOME` is unset for background daemons; deploy keys must live on the persistent mSATA mount (`/mnt/telemetry-data/`).

### Docker Module Gotcha

`ansible.builtin.docker_container` does not exist. Always use `community.docker.docker_container`. Docker port mappings follow `HOST:CONTAINER` order.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment targets via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod and Dev run as separate OpenRC services (`ee-kanban` / `ee-kanban-dev`) with independent workspaces under `/mnt/telemetry-data/`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies it as `project` vs `harness`. For harness bugs, the system snapshots the project state, checks out a `fix/<rca-id>` branch, patches the modular file, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR for human review and merge.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| SSH prototype staging | `sandbox.home` | `8095` |
| Pi-hole DNS | `pihole.home` | `53` |

### Known Port Conflicts

- `8080` on `sandbox-pi` (`192.168.1.99`) — occupied by `python3`. Check `ss -tulpn` before assigning sandbox ports.
- Docker port mappings must be `HOST:CONTAINER` (not reversed).

### SSH & Known Hosts

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### File Transfer Pattern

For deploying git-initialized project directories, avoid `scp -r` (fails on read-only `.git/objects/*` with mode `0444`). Use:

```
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Caddy & Ansible Inline Strings

Passing Caddy redirect syntax (`{uri}`) inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead.

### Pi-hole v6 `dns.hosts` Format

`pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as source of truth.

### OpenRC Daemon Environment

On diskless Alpine nodes, OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mount and pass `-o StrictHostKeyChecking=no` explicitly. For process management, pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`, launches `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)`, and sleeps `0.6s` so the port is bound before returning.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that test and ship code changes |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:01 PM EST.*
