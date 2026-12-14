# Ansible Deployment & Operational Runbooks

## Purpose & Architecture

Ansible serves as the primary configuration management and deployment engine for the homelab cluster. Playbooks live in `~/homelab-iac/playbooks/` and target nodes defined in `~/homelab-iac/inventory.ini`. The architecture follows a hub-and-spoke model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing configurations over SSH to edge nodes running diverse operating systems — from ARM64 Raspberry Pis to Alpine Linux appliances.

The system enforces a **Flux-Resilient Hardware Standard**: mutable hardware state (RAM size, DIMM counts, GPU models, `/dev/sd*` paths, NIC names like `enp9s0`) is never hardcoded in `profile_infra.yaml`, playbooks, or systemd units. The `profile_infra.yaml` file remains declarative for roles and intended services only.

Key playbooks in active use:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Provision AGX Orin node |
| `pihole.yml` | Deploy Pi-hole DNS |
| `sync-network-truth.yml` | Reconcile network state |
| `otterwiki.yml` | Deploy OtterWiki service |
| `remove-gpt-sovits.yml` | Tear down GPT-SoVITS |

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster. It maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` once silently overrode `hosts.yml` and ran playbooks on `ai-master` instead of the intended target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | SSH key: `id_ed25519_homelab` |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |

**Pre-flight check pattern:** Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks. This catches connection misconfigurations before they cause damage.

### SSH Key Management

Passwordless SSH is established via `ssh-copy-id` using `/home/maynard/.ssh/id_ed25519_homelab.pub`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Module Selection

Use `community.docker.docker_container` (not the nonexistent `ansible.builtin.docker_container`). For Alpine Linux targets, use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management. Docker port mappings follow `HOST:CONTAINER` order.

### Port Conflicts & Verification

Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Check `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` to confirm end-to-end LAN reachability.

## Deployment & Wiring

### Playbook Execution

Run playbooks with explicit inventory paths:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

Use `--check --diff` for dry runs before applying changes.

### OtterWiki Migration Procedure

1. **Stop** the container on the source node: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve container UIDs/GIDs
3. **Update** `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. **Verify** `http://wiki.home` loads and logins work, then clean up old host

### EE Kanban Deployment Gotchas

The `ee-kanban` service runs on diskless Alpine (`infra-pi-01.home:8088`) backed by `/mnt/telemetry-data/kanban`. Key operational lessons:

- **OpenRC `HOME` issue:** Background processes fail with exit 255 because `HOME` is unset. Store deploy keys on the persistent mount and pass `-o StrictHostKeyChecking=no`.
- **Git directory copying:** `scp -r` fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination:** Remote `pkill -f` can kill its own SSH shell. Use a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible:** Inline `-a` strings containing `{uri}` trigger Jinja2 errors. Use `ansible -m script` or `blockinfile` instead.

### Flux-Resilient Standard (Enforcement)

Never hardcode mutable hardware state in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only. Treat hardware discovery as a runtime concern, not a configuration-time constant.

### Ticket Lifecycle

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. This is a guardrail enforced in the `lab-runner` component.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **YAML** | Yet Another Markup Language — human-readable config format used in Ansible inventories |
| **UID/GID** | User ID / Group ID — numeric identifiers that control file ownership in Linux |
| **OpenRC** | A service manager used by Alpine Linux (alternative to systemd) |
| **APK** | Alpine Package Keeper — the package manager on Alpine Linux |
| **Jinja2** | Templating engine used by Ansible to interpolate variables in playbooks |
| **`--check --diff`** | Ansible flags for dry-run mode showing what *would* change without applying |
| **`delegate_to`** | Ansible directive to run a task on a different host than the playbook target |
| **Flux-Resilient** | Design principle: never hardcode hardware-specific values that can change between reboots or migrations |
| **Scout & Surgeon** | Multi-node AST editing pipeline: scout code on one node, draft edits on another, apply after approval |
| **`rsync -aHAX --numeric-ids`** | File sync preserving all attributes, hard links, ACLs, and raw numeric UIDs/GIDs |
| **`apkovl`** | Alpine Overlay — a persistent layer for diskless Alpine installations |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:57 AM EST.*
