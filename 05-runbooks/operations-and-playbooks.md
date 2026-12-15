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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override with `ansible_connection: local` once caused playbooks to silently execute on `ai-master` instead of the intended target.

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Profiles

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01.home` (`:8088`) | EE-Kanban prod plane |
| `pihole.home` | DNS + apkovl persistence |

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Use `community.general.apk` for Alpine package management.
- Use `ansible.builtin.service` for OpenRC service control on Alpine nodes.
- Docker port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` or higher.

### EE-Kanban Dual-Instance CI/CD

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` |
| `-e target_env=dev` | Dev on `:8089` |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) with paired workers. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. The self-healing pipeline snapshots failing projects, patches harness code on a `fix/*` branch, replays against Dev (`:8089`), and opens a GitHub PR for human review.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test**: Always run `ansible -i inventory.ini <group> -m ping` before executing new playbooks.
2. **Port audit**: Run `ss -tulpn` on the target to confirm the desired port is free.
3. **SSH key verification**: Confirm passwordless SSH and `sudo` access on the target node.
4. **Architecture check**: On `sandbox-pi`, verify container images support `linux/arm64`.

### Common Deployment Patterns

**Standard playbook run:**
```bash
ansible-playbook -i inventory.ini playbooks/<playbook>.yml
```

**HTTP verification from control node:**
Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability after deploying containers on remote nodes.

**File streaming (avoiding `.git` permission issues):**
```bash
tar --exclude=.git -cf - -C <src> . | ssh <host> tar -xf - -C <dst>
```
This avoids `scp -r` failures on read-only `.git/objects/*` files (`0444` permissions).

**Caddy config via Ansible:**
Never pass `{uri}` inside `ansible -m shell -a` strings — Jinja2 will interpret it. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### Alpine-Specific Wiring

Alpine nodes (`appliance-pi`, `infra-pi-01`) use OpenRC instead of systemd. Service management uses `ansible.builtin.service`. For diskless Alpine setups, deploy keys are stored on persistent mounts (e.g., `/mnt/telemetry-data/kanban/.ssh/`) and passed explicitly via `-o UserKnownHostsFile` since `HOME` may be unset in OpenRC daemon contexts.

### Ticket Lifecycle

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. This is enforced as a guardrail in the lab-runner tooling.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **RCA** | Root Cause Analysis — the process of identifying why a failure occurred before fixing it. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution. |
| **TLA** | Three-Letter Acronym — any abbreviation made of three capitalised letters (e.g., DNS, AST). |
| **apkovl** | Alpine Package Overlay — a tarball that persists custom packages and config on diskless Alpine Linux. |
| **OpenRC** | The default init system on Alpine Linux; manages services without systemd. |
| **hub-and-spoke** | Architecture where one central node (hub) pushes configuration outward to many edge nodes (spokes). |
| **Flux-Resilient Standard** | A design rule: never hardcode hardware-specific values (disk paths, NIC names) that can change between reboots or hardware swaps. |
| **`host_vars`** | Per-host variable files in Ansible that override group-level settings; can silently change connection behaviour if misconfigured. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:10 PM EST.*
