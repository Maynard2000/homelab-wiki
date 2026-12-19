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

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` is configured on sandbox and appliance nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Platform-Specific Modules

Different operating systems require different Ansible modules:

- **Alpine Linux** (`appliance-pi`, `infra-pi-01`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. No `systemd` is available.
- **ARM64 Raspberry Pi** (`sandbox-pi`): Always verify container images support `linux/arm64` before deploying. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- **Docker port mappings**: Always specify `HOST:CONTAINER` order. Check `ss -tulpn` before assigning ports — `8080` is occupied on `sandbox-pi` by a `python3` service.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook manages two isolated planes on `infra-pi-01.home`:

| Instance | Port | Branch | Ingress |
|---|---|---|---|
| Prod | `8088` | `main` | `kanban.home` |
| Dev | `8089` | `develop` | `kanban-dev.home` |

Deploy commands:

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via Alpine `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` survive reboots through this mechanism.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new or modified node:

1. **Ping test**: `ansible -i <inventory> <group> -m ping` — confirms SSH connectivity and Python availability.
2. **Port audit**: `ss -tulpn` on the target to avoid binding conflicts.
3. **Inventory audit**: Verify no stale `host_vars` files override connection settings.

### Known Gotchas & Fixes

- **Caddy `{uri}` in Ansible shell strings**: Jinja2 template syntax errors occur when passing `redir https://...{uri}` inside `ansible -m shell -a`. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **`scp -r` on git-initialized directories**: Read-only `.git/objects/*` files cause exit code `1`/`255`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` matches its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with `exit status 255`. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `-o StrictHostKeyChecking` options.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: escalated tasks trigger snapshot freezing under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`, harness patches are applied on `fix/<rca-id>` branches, unit tests run via `pytest -v`, and verified fixes are replayed against the live Dev instance on port `8089` before a GitHub PR is opened for human review and merge.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | Open-source automation tool that configures remote systems over SSH using YAML playbooks — no agent required on targets. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick inserted into a motherboard slot. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Jinja2** | Python templating engine

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:29 AM EST.*
