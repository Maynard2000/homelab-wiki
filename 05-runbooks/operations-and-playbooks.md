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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/` override file once silently forced playbooks to execute on `ai-master` instead of the intended target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, diskless |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Platform-Specific Modules

Different operating systems require different Ansible modules:

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` is available.
- **Docker containers**: Always use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist. Port mappings follow `HOST:CONTAINER` syntax.
- **ARM64 nodes** (`sandbox-pi`): Always verify container images support `linux/arm64` before deployment.

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` (`192.168.1.99`) is occupied by an existing `python3` service. Sandbox staging uses `8088:80` instead. Always run `ss -tulpn` before assigning new ports. EE-Kanban uses ports `8088` (prod) and `8089` (dev) on `infra-pi-01.home`.

### EE-Kanban Dual-Instance Architecture

The `deploy-ee-kanban.yml` playbook manages two parallel planes:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + worker |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + worker |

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

Persistence on diskless Alpine is handled via `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are all captured in the overlay.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a staging node, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This catches stale `host_vars` overrides, SSH key issues, and connection method misconfigurations before they cause silent local execution.

### File Transfer Patterns

Direct `scp -r` of git-initialized directories fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). The verified pattern streams via tar:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### HTTP Verification

Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` in playbooks, ensuring end-to-end LAN reachability rather than just local binding.

### Caddy & Jinja2 Conflicts

Passing Caddy redirect strings containing `{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings.

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated self-healing loop: tasks hitting `3/3 ESCALATED` trigger RCA classification, snapshot freezing under `/mnt/telemetry-data/kanban/rca_snapshots/`, automated patching on `fix/<rca-id>` branches, pytest validation, live Dev replay verification, and GitHub PR creation via `GITHUB_TOKEN`.

### Pi-hole DNS Integration

Pi-hole v6 `dns.hosts` output uses unquoted bracketed format that breaks `json.loads()`. The fix strips brackets, splits on commas, and writes back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth for DNS entries.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code |
| **DNS** | Domain Name System — translates domain names to IP addresses; Pi-hole acts as a DNS server with ad-blocking |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes |
| **LLM** | Large Language Model — AI model used by EE-Kanban's automated task processing and RCA |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd |
| **PR** | Pull

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:43 PM EST.*
