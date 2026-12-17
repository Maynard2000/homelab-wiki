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

SSH key authentication uses the dedicated homelab key at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key.

### Node-Specific Constraints

| Node | OS / Runtime | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux | `apk` + OpenRC, no `systemd` |
| `infra-pi-01.home` | Alpine (diskless) | OpenRC daemons, `apkovl` overlay |

For Alpine nodes, use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers require `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist.

### Port Assignments

Port `8080` on `sandbox-pi` is reserved (occupied by a `python3` service). Sandbox staging uses port `8088`. EE-Kanban prod runs on `infra-pi-01.home:8088`, dev on `:8089`, and SSH prototype staging on `sandbox.home:8095`. Always check `ss -tulpn` before assigning new ports.

## Deployment & Wiring

### Running Playbooks

Standard invocation from `ai-master`:

```bash
ansible-playbook -i inventory.ini <playbook>.yml
```

For EE-Kanban dual-instance deploys:

```bash
# Production (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

### Pre-Flight Verification

Before running any new staging playbook, always ping the target:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` with `ansible.builtin.uri` to confirm end-to-end LAN reachability.

### SSH Key Management

If a node's IP changes or host keys rotate, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify connectivity via `discover_nodes` (which updates `inventory.json`), and commit with `git_sync`.

### Diskless Alpine Persistence

On `infra-pi-01`, OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` to survive reboots on diskless hardware.

### Self-Healing PR Pipeline

The EE-Kanban worker implements an automated RCA loop: tasks hitting `3/3 ESCALATED` trigger classification, snapshot freezing under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`, branch creation (`fix/<rca-id>`), `pytest -v` validation, live Dev replay on `:8089`, and a GitHub PR via `GITHUB_TOKEN`. Human review and merge to `main` completes the cycle.

### Jinja2 & Shell Gotchas

When passing strings containing `{uri}` (Caddy redirects) inside `ansible -m shell -a`, Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead. For file streaming to targets, use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` rather than `scp -r` to avoid read-only `.git/objects` failures.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **RCA** | Root Cause Analysis — automated diagnosis of failures to generate targeted fixes |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with relevant document context |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **`apkovl`** | Alpine Package Overlay — a tarball persisting filesystem changes on diskless Alpine installations |
| **`apkovl.tar.gz`** | The compressed overlay archive committed to persistent storage to survive reboots |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick; its count/size is mutable hardware state |
| **NIC** | Network Interface Controller — the hardware providing network connectivity (e.g., `enp9s0`) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes configuration to many edge nodes (spokes) |
| **Flux-Resilient** | Design principle: never hardcode values that change with hardware swaps or reboots |
| **`host_vars`** | Per-host variable files in Ansible that override group-level settings (precedence risk

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:08 AM EST.*
