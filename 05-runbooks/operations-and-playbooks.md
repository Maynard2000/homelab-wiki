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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/sandbox-pi.yml` override once silently forced playbooks to execute on `ai-master` instead of the intended target.

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Profiles

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, LLM host |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |
| `infra-pi-01.home` | Prod/Dev | Alpine, EE-Kanban |
| `pihole.home` | DNS | Pi-hole v6, apkovl |

### OS-Specific Module Selection

Different targets require different Ansible modules. `sandbox-pi` runs ARM64 Linux with Docker — always verify container images support `linux/arm64`. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). `appliance-pi` runs Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland) — use `community.general.apk` and `ansible.builtin.service`.

### Port Reservation Rules

Avoid port `8080` on `sandbox-pi` (`192.168.1.99`) — a `python3` service already binds `0.0.0.0:8080`. Use `8088:80` for sandbox staging instead. Always check `ss -tulpn` before assigning ports, and verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs a prod/dev split on `infra-pi-01.home`:

| Instance | Port | Workspace |
|---|---|---|
| Prod (`main`) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `8089` | `/mnt/telemetry-data/kanban-dev` |

Deploy commands from `~/homelab-iac`:

- **Prod:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **Specific PR branch:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>`

Persistence is handled via Alpine `apkovl` overlays committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`. OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` all survive reboots through this mechanism.

### Self-Healing PR Pipeline

The automated RCA loop triggers when a task hits `3/3 ESCALATED`. The `worker.py` classifies the bug as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, replays against the live Dev instance on `:8089`, and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

### Diskless Alpine Gotchas

OpenRC background processes on diskless Alpine fail with `exit status 255` because `HOME` is unset and `/.ssh/known_hosts` is not writable. The fix: store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`. When copying git-initialized project directories, use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead of `scp -r` to avoid read-only `.git/objects/*` permission errors.

### Pi-hole v6 Configuration

Pi-hole v6's `dns.hosts` format prints unquoted bracketed items that break `json.loads()`. Strip `[` / `]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth for DNS entries.

### Caddy & Ansible Template Conflicts

Passing Caddy redirect syntax (`redir https://...{uri}`) inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **DNS** | Domain Name System — translates domain names to IP addresses; Pi-hole acts as a DNS server with ad-blocking |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **LLM** | Large Language Model — AI model used for automated code analysis and root-cause classification |
| **NIC** | Network

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:45 PM EST.*
