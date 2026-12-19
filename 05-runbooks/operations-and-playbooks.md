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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to silently execute on `ai-master` instead of the intended target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` is configured on sandbox and appliance nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Docker & Container Modules

Always use `community.docker.docker_container` — never `ansible.builtin.docker_container`, which does not exist. Docker port mappings follow `HOST:CONTAINER` syntax. On `sandbox-pi`, port `8080` is occupied by an existing `python3` service; use `8088` or higher for staging containers. Verify available ports with `ss -tulpn` before assigning.

### Alpine Linux Considerations

Alpine nodes (`appliance-pi`, `infra-pi-01`) use `apk` + OpenRC with no `systemd` and busybox userland. Use `community.general.apk` for package management and `ansible.builtin.service` for service control. Diskless Alpine nodes persist state via `apkovl` overlays committed on `pihole.home`.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment targeting via extra vars:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev mirrors this with `ee-kanban-dev` services and workspace `/mnt/telemetry-data/kanban-dev`. Ingress routes `kanban.home` and `kanban-dev.home` through Caddy to the respective ports.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.
2. **Port audit**: Run `ss -tulpn` on the target to confirm the desired port is free.
3. **SSH verification**: Confirm passwordless SSH and `sudo` access from `ai-master`.
4. **`host_vars` audit**: Check for stale override files that may set `ansible_connection: local`.

### Known Port Assignments

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| EE-Kanban SSH staging | `sandbox.home` | `8095` |
| Reserved (occupied) | `sandbox-pi` | `8080` |

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated self-healing loop. When a task hits `3/3 ESCALATED`, `worker.py` classifies the failure as `project` vs `harness`. For harness bugs, the system snapshots project state, checks out a `fix/<rca-id>` branch, patches the relevant module, runs `pytest -v`, replays against the Dev instance on `:8089`, and opens a GitHub PR for human review. After merge to `main`, deploy with `target_env=prod`.

### Common Gotchas

- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **`scp -r` on git-initialized directories**: Read-only `.git/objects/*` files cause failures on subsequent deploys. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill` commands can match their own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed text, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | Open-source automation tool that configures remote systems over SSH using YAML playbooks — no agent required on targets. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used by Scout & Surgeon to understand and edit source files programmatically. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **Caddy** | A web server that handles TLS certificates and reverse-proxy routing automatically. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick; its count/size is mutable hardware state. |
| **Flux-Resilient Standard** | A design rule: never hardcode hardware-specific values (RAM, disk paths, NIC names) that change between reboots or replacements. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:07 AM EST.*
