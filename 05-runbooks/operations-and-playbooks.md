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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute on `ai-master` instead of the intended remote node.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine Linux, OpenRC |

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox and appliance nodes.

### Module & Collection Pitfalls

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Use `community.general.apk` for Alpine package management.
- Use `ansible.builtin.service` for OpenRC-based systems (no `systemd` on Alpine).
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` instead.

### Profile Infrastructure

`profile_infra.yaml` declares node roles and intended services. The `_wiki_planner.py` tooling reads this file to auto-generate per-node wiki pages. It parses `nodes` as either a dict or list, sanitizes hostnames, and maps each node to a documentation slug.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a remote node:

```bash
ansible -i inventory.ini <group> -m ping
```

This confirms SSH connectivity and correct `ansible_connection` settings. If a node's IP has changed, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Service Deployment Patterns

**Container services** (e.g., EE Kanban on `infra-pi-01.home:8088`): Deploy via Docker Compose or `community.docker.docker_container`. For diskless Alpine nodes, store deploy keys on persistent mounts (`/mnt/telemetry-data/`) and pass `-o StrictHostKeyChecking=no` for OpenRC background processes where `HOME` is unset.

**File sync**: Use `rsync -aHAX --numeric-ids` for container data directories. For git-initialized project directories, stream via `tar --exclude=.git` to avoid read-only `.git/objects` permission errors.

**Pi-hole DNS**: The `pihole.yml` playbook is the source of truth for DNS host entries. Pi-hole v6's `dns.hosts` format requires stripping bracket notation and splitting on commas before JSON parsing.

**Caddy redirects**: Never pass `{uri}` inside `ansible -m shell -a` strings — it triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### OtterWiki Migration Runbook

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify: `ansible-playbook -i inventory.ini playbooks/otterwiki.yml --check --diff`
5. Confirm `http://wiki.home` loads correctly, then decommission old host

### Verification & HTTP Checks

Delegate HTTP endpoint checks to `localhost` (`ai-master`) via `delegate_to: localhost` using `ansible.builtin.uri`. This verifies end-to-end LAN reachability from the control node rather than from the target itself.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **UID/GID** | User ID / Group ID — numeric identifiers for file ownership |
| **HTTP** | HyperText Transfer Protocol — foundation of data communication on the web |
| **Jinja2** | Templating engine used by Ansible for dynamic content in playbooks |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces systemd) |
| **Hub-and-spoke** | Architecture where one central node controls and pushes config to many edge nodes |
| **Flux-Resilient** | Design principle: never hardcode mutable hardware state; detect at runtime |
| **Scout & Surgeon** | 3-tier AST editing pipeline: scout targets, draft edits, stage diffs for approval |
| **`host_vars`** | Ansible variable files scoped to a specific host; can override group/inventory vars |
| **`delegate_to`** | Ansible directive to run a task on a different host than the current target |
| **`--check --diff`** | Ansible dry-run flags: simulate changes and show diffs without applying them |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:55 AM EST.*
