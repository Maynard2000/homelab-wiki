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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once caused playbooks to silently execute on `ai-master` instead of the intended target.

**SSH key:** `/home/maynard/.ssh/id_ed25519_homelab` is deployed to all managed nodes via `ssh-copy-id`. Passwordless SSH and `sudo` are verified before any playbook execution.

### Node Inventory

| Node | Role / OS |
|---|---|
| `ai-master` (`192.168.1.102`) | Control node, Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux, OpenRC |
| `infra-pi-01` (`pihole.home`) | Pi-hole DNS, EE-Kanban host |
| `orin-nano` | AST contract mapping |
| `z170n` | Scout target slices |
| `agx-orin` | Draft verified edits |

### Platform-Specific Rules

- **ARM64 nodes (`sandbox-pi`):** Always verify container images support `linux/arm64`. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Docker port mappings follow `HOST:CONTAINER` syntax.
- **Alpine Linux (`appliance-pi`, `infra-pi-01`):** Uses `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`. Diskless Alpine persists state via `apkovl` overlays committed on `pihole.home`.
- **Port reservations:** Avoid port `8080` on `sandbox-pi` (`192.168.1.99`) — a `python3` service already binds there. Use `8088` for sandbox staging.

### EE-Kanban Dual-Instance Deployment

The `deploy-ee-kanban.yml` playbook supports three deployment modes:

| Command | Target |
|---|---|
| `-e target_env=prod` | Prod on `:8088` (`main` branch) |
| `-e target_env=dev` | Dev on `:8089` (`develop`) |
| `-e git_branch=fix/<br>` | Specific PR to Dev |

Prod and Dev run as separate OpenRC services (`ee-kanban` / `ee-kanban-dev`) with independent workspaces under `/mnt/telemetry-data/`. Persistence is maintained by committing OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` into `infra-pi-01.apkovl.tar.gz`.

## Deployment & Wiring

### Pre-Flight Checks

1. **Ping test:** Always run `ansible -i inventory.ini <group> -m ping` before executing new playbooks.
2. **Port audit:** Run `ss -tulpn` on the target to confirm no port conflicts before assigning sandbox ports.
3. **Known hosts:** If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### HTTP Verification Pattern

Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` with `ansible.builtin.uri` — this checks end-to-end LAN reachability rather than just local process status.

### Caddy & DNS Integration

When configuring Caddy redirects inside Ansible, never pass `{uri}` inside `ansible -m shell -a` strings — this triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead. Pi-hole v6 `dns.hosts` output uses unquoted bracketed format; strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Self-Healing PR Pipeline

The EE-Kanban system implements an automated RCA (Root Cause Analysis) loop:

1. Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness` bugs.
2. For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. Patched code syncs to Dev (`:8089`), restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
5. A PR is opened on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human review and merge to `main` triggers prod deploy.

### File Transfer Gotchas

- **Never use `scp -r`** for git-initialized directories — read-only `.git/objects/*` files (`0444`) cause failures on subsequent deploys. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **Never use `pkill -f`** in remote SSH commands where the pattern matches the SSH command string itself — it self-terminates. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.

### Ticket Management

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Large tool outputs are spooled and secrets are redacted before logging.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:58 AM EST.*
