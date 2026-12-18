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
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, LLM runner |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC, no systemd |
| `infra-pi-01` (`home:8088`) | Prod | Diskless Alpine, EE-Kanban |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are provisioned on sandbox nodes. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Module Pitfalls

- Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.
- Docker port mappings follow `HOST:CONTAINER` order.
- On Alpine (`appliance-pi`), use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` for staging.
- Verify open ports with `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint checks should use `delegate_to: localhost` to verify LAN reachability from `ai-master`.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod (`:8088`, `main` branch) |
| `-e target_env=dev` | Dev (`:8089`, `develop` branch) |
| `-e git_branch=fix/<name>` | Specific PR to Dev |

Prod and Dev run as OpenRC services (`ee-kanban` / `ee-kanban-dev`) with worker daemons. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. The self-healing PR pipeline snapshots failing project state, patches harness code on a `fix/*` branch, replays against Dev (`:8089`), and opens a GitHub PR for human review.

## Deployment & Wiring

### Pre-Flight Checklist

1. **Ping test**: `ansible -i inventory.ini <group> -m ping` — always run before a new playbook.
2. **Port audit**: `ss -tulpn` on target to confirm no conflicts.
3. **SSH key check**: Verify `ssh-copy-id` has been run and `host_vars` files don't override connection settings.
4. **Hardware standard**: Confirm no mutable hardware state is hardcoded in the playbook or `profile_infra.yaml`.

### Common Deployment Patterns

**Container staging on `sandbox-pi`:**
Deploy containers with `community.docker.docker_container`, map ports avoiding `8080`, and verify via `ansible.builtin.uri` delegated to `localhost`.

**Diskless Alpine services:**
OpenRC scripts and config live on persistent mSATA mounts (`/mnt/telemetry-data/`). Store deploy keys on the mount and pass `-o StrictHostKeyChecking=no` for background processes where `HOME` is unset.

**File sync without `.git` conflicts:**
Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead of `scp -r` to avoid read-only `.git/objects` permission errors.

**Pi-hole DNS config:**
Pi-hole v6 `dns.hosts` output is unquoted bracketed format — strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json>'`. Keep `playbooks/pihole.yml` as source of truth.

**Caddy redirects in Ansible:**
Never pass `{uri}` inside `ansible -m shell -a` strings — Jinja2 will interpret it. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### Known-Hardcoded Ports

| Service | Port | Host |
|---|---|---|
| EE-Kanban Prod | `8088` | `infra-pi-01` |
| EE-Kanban Dev | `8089` | `infra-pi-01` |
| Sandbox staging | `8088` | `sandbox-pi` |
| SSH prototype | `8095` | `sandbox.home` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick; its count/size is mutable hardware state. |
| **GPU** | Graphics Processing Unit — a hardware accelerator; model name is mutable and must not be hardcoded. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files. |
| **LLM** | Large Language Model — the AI model running on `ai-master` for automation tasks. |
| **NIC** | Network Interface Controller — a network adapter; its OS-assigned name (e.g., `enp9s0`) is mutable. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, replacing `systemd`. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:30 PM EST.*
