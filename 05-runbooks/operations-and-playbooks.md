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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced playbooks to execute locally on `ai-master` instead of reaching `sandbox-pi` (`192.168.1.99`).

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01` (`home:8088`) | Diskless Alpine | OpenRC, `apkovl` overlay |

On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management — there is no `systemd`. On `sandbox-pi`, Docker modules must use `community.docker.docker_container` (not `ansible.builtin.docker_container`), and port `8080` is reserved by an existing Python service.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<br>` | Specific PR to Dev |

Prod and Dev run as separate OpenRC services (`ee-kanban` / `ee-kanban-dev`) with independent workspaces under `/mnt/telemetry-data/`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new or changed node:

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: Run `ss -tulpn` on the target to identify occupied ports before assigning container mappings.
3. **`host_vars` audit**: Ensure no stale `host_vars/*.yml` files override `ansible_connection` to `local`.

### Known Port Assignments

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01.home` | `8088` |
| EE-Kanban Dev | `infra-pi-01.home` | `8089` |
| EE-Kanban Staging | `sandbox.home` | `8095` |

### Diskless Alpine Persistence

On diskless Alpine nodes, OpenRC scripts, `/opt/` binaries, and `/etc/sudoers.d/` entries must be committed into the `apkovl` overlay tarball. Deploy keys are stored on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/`) because `HOME` is unset in OpenRC daemon contexts and `/.ssh/known_hosts` is not writable on the tmpfs root.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: escalated tasks trigger a project snapshot, a `fix/<rca-id>` branch is created, unit tests run via `pytest -v`, and a live Dev replay gate verifies the fix before opening a GitHub PR. The `GITHUB_TOKEN` is stored at `/mnt/telemetry-data/kanban/.github_env` with mode `0600`.

### Common Deployment Gotchas

- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own process. Filter by PID (`int(p) != os.getpid()`) and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 interprets `{uri}` as template syntax. Use `ansible.builtin.blockinfile` or `ansible -m script` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed text, not valid JSON. Strip brackets, split on commas, and write back via `pihole-FTL --config`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | Agentless configuration management tool that uses SSH to push YAML playbooks to remote nodes. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick installed in a motherboard slot. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files rather than manual setup. |
| **Jinja2** | Python templating engine used by Ansible to interpolate variables inside YAML and shell strings. |
| **mSATA** | A compact SATA form factor for SSD storage, used here as persistent disk on diskless Pis. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd. |
| **`apkovl`** | Alpine Package Overlay — a tarball that persists custom packages, configs, and scripts across reboots on diskless Alpine

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:03 AM EST.*
