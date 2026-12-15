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

**Verified connection targets:**

| Node | OS / Runtime | SSH Key |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | Alpine (apk, OpenRC) | `id_ed25519_homelab` |
| `ai-master` (`192.168.1.102`) | Control node | local |

Before running any new playbook, always verify connectivity:

```bash
ansible -i inventory.ini <group> -m ping
```

### Module Selection

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Use `community.general.apk` for Alpine package management.
- Use `ansible.builtin.service` for OpenRC service control on Alpine nodes.
- Docker port mappings follow `HOST:CONTAINER` order.

### Port Discipline

Port `8080` on `sandbox-pi` (`192.168.1.99`) is reserved by an existing `python3` service. Always run `ss -tulpn` before assigning sandbox ports. The verified sandbox staging port is `8088`.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports environment targeting via extra vars:

| Environment | Command | Port |
|---|---|---|
| Prod (`main`) | `-e target_env=prod` | `8088` |
| Dev (`develop`) | `-e target_env=dev` | `8089` |
| PR branch | `-e target_env=dev -e git_branch=fix/<branch>` | `8089` |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) on `infra-pi-01.home`, backed by persistent storage at `/mnt/telemetry-data/kanban` and `/mnt/telemetry-data/kanban-dev`. OpenRC scripts and sudoers entries are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home` for diskless persistence.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, the worker classifies the bug as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state, `rca_ops.run_harness_pr_pipeline()` patches the code on a `fix/<rca-id>` branch, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR for human review.

## Deployment & Wiring

### SSH Key Management

If a node's IP changes, remove the stale host key on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Diskless Alpine Considerations

On diskless Alpine nodes, OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is not writable. Store deploy keys on the persistent mSATA mount (e.g., `/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass explicit `-o StrictHostKeyChecking=no -o UserKnownHostsFile=<path>` flags.

### Safe File Sync Pattern

Copying git-initialized directories via `scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Use the tar-stream pattern instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```

### Caddy & Ansible Inline Strings

Passing Caddy redirect syntax (`{uri}`) inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing curly-brace variables.

### Pi-hole v6 `dns.hosts` Parsing

`pihole-FTL --config dns.hosts` prints unquoted bracketed items that break `json.loads()`. Strip `[` / `]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

### Pre-Flight Checklist

1. Verify `ansible_connection: ssh` in inventory and no stale `host_vars` overrides.
2. Run `ansible -m ping` against target group.
3. Check `ss -tulpn` on target for port conflicts.
4. Confirm SSH key is installed (`ssh-copy-id`).
5. Execute playbook with appropriate `-e` vars.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before applying a fix. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative, version-controlled files rather than manual steps. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:28 PM EST.*
