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

SSH keys are managed via `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH with this key. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | `apk` + `community.general.apk` |
| `infra-pi-01` (`home:8088`) | Diskless Alpine | OpenRC, `apkovl` persistence |

On `appliance-pi`, there is no `systemd` — use `community.general.apk` for packages and `ansible.builtin.service` for service management. Docker containers on `sandbox-pi` must use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Port Assignments & Conflicts

Port `8080` on `sandbox-pi` is reserved by an existing `python3` service. Sandbox staging uses port `8088` instead. Always run `ss -tulpn` before assigning new ports. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a dual-plane architecture on `infra-pi-01`:

| Plane | Port | Services |
|---|---|---|
| Prod (`main`) | `8088` | `ee-kanban` + worker |
| Dev (`develop`) | `8089` | `ee-kanban-dev` + worker |

**Deploy commands** (run from `~/homelab-iac`):

- **Prod:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod`
- **Dev:** `ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev`
- **Specific PR branch:** add `-e git_branch=fix/<branch>`

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`, all committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

The automated RCA loop triggers when a task hits `3/3 ESCALATED`:

1. **Snapshot** — `worker.py` classifies `project` vs `harness` bugs; harness bugs freeze state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Test** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **PR & Merge** — Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, pulls on `ai-master`, and deploys `target_env=prod`.

### Common Deployment Gotchas

- **Diskless Alpine `HOME` issue:** OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git` dirs:** Overwrites fail on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination:** The remote command string matches its own process. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings:** Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format:** Output is unquoted bracketed items that break `json.loads()`. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Pre-Flight Checklist

Before running any new playbook against a target:

1. Verify `ansible_connection` is `ssh` (check both `hosts.yml` and any `host_vars/` overrides).
2. Ping the target: `ansible -i inventory.ini <group> -m ping`.
3. Confirm port availability with `ss -tulpn` on the target.
4. Ensure SSH key is installed: `ssh-copy-id -i ~/.ssh/id_ed25519_homelab.pub maynard@<target>`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:10 AM EST.*
