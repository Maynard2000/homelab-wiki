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

SSH key authentication uses the dedicated homelab key at `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with passwordless `sudo` enabled.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | No `systemd`; use `apk` |
| `infra-pi-01` (`home:8088`) | Alpine/OpenRC | Diskless; `apkovl` overlay |

For `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.

### Reserved Ports & Pre-Flight Checks

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Always run `ss -tulpn` before assigning sandbox ports. The verified sandbox staging port is `8088:80`. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a dual-plane architecture on `infra-pi-01`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + worker |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + worker |

Deployment commands:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a staging node, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

If SSH host keys change (e.g., after a reinstall), clear the stale entry on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Known Deployment Gotchas

1. **Diskless Alpine `HOME` & `known_hosts`**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`.

2. **`scp -r` on `.git/objects`**: Git-initialized directories fail on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.

3. **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.

4. **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur when passing `redir https://...{uri}` inline. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

5. **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items that break `json.loads()`. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Self-Healing PR Pipeline

The EE-Kanban system includes an automated RCA (Root Cause Analysis) loop: tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify bugs. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` patches and tests on Dev (`:8089`), then opens a GitHub PR for human review and merge.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **RCA** | Root Cause Analysis — systematic process of identifying the origin of a fault, often automated here |
| **RAG** | Retrieval-Augmented Generation — pattern where relevant documents are fetched to ground LLM responses |
| **TLA** | Three-Letter Acronym — shorthand

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:44 PM EST.*
