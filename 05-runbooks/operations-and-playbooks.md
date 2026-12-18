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

**Verified connection pattern:**

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Always run a ping test before executing new staging playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | No `systemd`; use `apk` |
| `infra-pi-01.home` | Alpine/OpenRC | Diskless; `apkovl` overlay |

For `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Sandbox staging uses port `8088:80` instead. Always check `ss -tulpn` before assigning new ports. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost`.

### SSH Key Management

The homelab SSH key is `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban system runs two planes on `infra-pi-01.home`:

| Plane | Port | Services | Ingress |
|---|---|---|---|
| Prod | `8088` | `ee-kanban` + worker | `kanban.home` |
| Dev | `8089` | `ee-kanban-dev` + worker | `kanban-dev.home` |

**Deployment commands:**

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

### OpenRC Persistence (Alpine Diskless Nodes)

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for persistence across reboots.

### Self-Healing PR Pipeline

1. **Escalation**: Task hitting `3/3 ESCALATED` triggers `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot & Branch**: `replay_gate.snapshot_project_for_rca()` freezes state; `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches, and runs `pytest -v`.
3. **Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads frozen snapshot, verifies fix.
4. **Human Merge**: Opens PR via `GITHUB_TOKEN`; review on GitHub, merge to `main`, deploy `target_env=prod`.

### Common Gotchas & Fixes

- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote command string matches its own process. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items. Strip `[`/`]`, split on `,`, write back via `pihole-FTL --config dns.hosts '<json_array>'`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated build-test-deploy pipelines |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **PR** | Pull Request — proposed code change awaiting review and merge |
| **RCA** | Root Cause Analysis — systematic investigation of a bug's origin |
| **SSH** | Secure Shell — encrypted remote terminal protocol used by Ansible |
| **TLA** | Three-Letter Acronym |
| **apkovl** | Alpine Package Overlay — tarball preserving Alpine config across reboots |
| **hub-and-spoke** | Architecture where one control node (`ai-master`) pushes config to all edge nodes |
| **Flux-Resilient Standard** | Rule: never hardcode mutable hardware state in configs or playbooks |
| **Scout & Surgeon** | 3-tier AST editing pipeline: map → scout → draft → human-approved patch |
| **`host_vars` precedence** | Per-host variable files override

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:46 AM EST.*
