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

**Verified connection targets:**

| Host | IP | OS / Notes |
|---|---|---|
| `ai-master` | `192.168.1.102` | Control node, SSH key source |
| `sandbox-pi` | `192.168.1.99` | ARM64 Pi, Docker |
| `appliance-pi` | `192.168.1.167` | Alpine, OpenRC, no systemd |
| `infra-pi-01.home` | — | Alpine, EE-Kanban prod/dev |

SSH authentication uses the dedicated key `~/.ssh/id_ed25519_homelab`. Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH with passwordless `sudo` enabled.

### Alpine Linux Considerations

`appliance-pi` runs Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Playbooks targeting this node must use `community.general.apk` for package management and `ansible.builtin.service` for service control. Docker containers on ARM64 nodes (`sandbox-pi`) must use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses port `8088:80` instead. Always run `ss -tulpn` before assigning new ports. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<br>` | Specific PR to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) with workers, backed by `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev` respectively. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
2. **Port audit**: Run `ss -tulpn` on the target to confirm no conflicts.
3. **SSH key verification**: If a node's IP has changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Known Deployment Gotchas

- **Diskless Alpine `HOME` issue**: OpenRC background processes fail with exit status `255` because `HOME` is unset. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking` options.
- **`scp -r` on `.git/objects`**: Git-initialized directories contain read-only `0444` files that block overwrites. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill -f` can match its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax conflicts with Caddy's `{uri}` placeholder. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed text, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated RCA (Root Cause Analysis) loop: tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug, snapshot project state, check out a `fix/<rca-id>` branch, run `pytest -v`, replay against the Dev instance on `:8089`, and open a GitHub PR for human review and merge.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipelines |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **NIC** | Network Interface Card — hardware providing network connectivity; named `enp9s0`, `eth0`, etc. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **PR** | Pull Request — a proposed code change submitted for review before merging |
| **RCA** | Root Cause Analysis — systematic investigation into why a failure occurred |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **TLA** | Three-Letter Acronym — abbreviations formed from initial letters of each word |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used in Ansible inventories |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:36 AM EST.*
