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

**Verified node inventory:**

| Node | OS / Role |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container sandbox |
| `appliance-pi` (`192.168.1.167`) | Alpine, OpenRC, busybox |
| `infra-pi-01.home` (`:8088`) | EE-Kanban prod plane |
| `infra-pi-01.home` (`:8089`) | EE-Kanban dev plane |

SSH key authentication uses `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### OS-Specific Module Selection

Different targets require different Ansible modules:

- **ARM64 Raspberry Pi (`sandbox-pi`):** Always verify container images support `linux/arm64`. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Docker port mappings follow `HOST:CONTAINER` syntax.
- **Alpine Linux (`appliance-pi`):** Uses `apk` + OpenRC with no `systemd`. Use `community.general.apk` for packages and `ansible.builtin.service` for service management.

### Port Reservation Rules

Port `8080` on `sandbox-pi` (`192.168.1.99`) is permanently reserved — an existing `python3` service binds `0.0.0.0:8080`. Always run `ss -tulpn` before assigning sandbox ports. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a remote node:

1. **Ping test:** `ansible -i inventory.ini <group> -m ping` — confirms SSH connectivity and correct `ansible_connection` setting.
2. **Port audit:** `ss -tulpn` on the target to identify occupied ports.
3. **`host_vars` audit:** Check for stale override files that may shadow `hosts.yml` settings.

### EE-Kanban Deployment

The `deploy-ee-kanban.yml` playbook supports dual-instance deployment with environment targeting:

| Command | Target |
|---|---|
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod` | Prod (`:8088`) |
| `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev` | Dev (`:8089`) |
| `... -e git_branch=fix/<branch>` | Specific PR to Dev |

Prod runs OpenRC services `ee-kanban` + `ee-kanban-worker` with workspace `/mnt/telemetry-data/kanban`. Dev runs `ee-kanban-dev` + `ee-kanban-dev-worker` with workspace `/mnt/telemetry-data/kanban-dev`. Persistence is committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Known Deployment Gotchas

- **Caddy `{uri}` in Ansible `-a` strings:** Jinja2 template syntax errors occur when passing `redir https://...{uri}` inline. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **`scp -r` on git-initialized directories:** Read-only `.git/objects/*` files (`0444`) cause exit code `1`/`255`. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination:** Remote `pkill -f 'http.server 8095'` matches its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.
- **Pi-hole v6 `dns.hosts` format:** Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Self-Healing PR Pipeline

When a task hits `3/3 ESCALATED`, `worker.py` classifies the bug as `project` vs `harness`. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`. The pipeline then checks out `fix/<rca-id>`, patches the modular file, runs `pytest -v`, replays against the live Dev instance (`:8089`), and opens a GitHub PR via `GITHUB_TOKEN` stored at `/mnt/telemetry-data/kanban/.github_env` (mode `0600`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code |
| **DNS** | Domain Name System — translates domain names to IP addresses; Pi-hole acts as a DNS sinkhole |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:03 AM EST.*
