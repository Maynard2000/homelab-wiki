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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars/` override file once silently forced playbooks to execute on `ai-master` instead of the intended target.

**Verified working pattern:** Always run `ansible -i <inventory> <group> -m ping` before executing any new or staging playbook.

### SSH Key Management

The homelab SSH key is `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Quirk |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no systemd |
| `infra-pi-01.home` | Diskless Alpine; mSATA mount |

For `appliance-pi`, use `community.general.apk` and `ansible.builtin.service` (not `systemd` module). Docker containers must use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist.

### Port Assignments

| Port | Service / Node |
|---|---|
| `8080` | Reserved on `sandbox-pi` (python3) |
| `8088` | EE-Kanban prod (`infra-pi-01`) |
| `8089` | EE-Kanban dev (`infra-pi-01`) |
| `8095` | SSH prototype staging (`sandbox`) |

Always check `ss -tulpn` before assigning sandbox ports. Docker port mappings follow `HOST:CONTAINER` syntax.

## Deployment & Wiring

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a single playbook with environment targeting:

```bash
# Deploy Prod (main branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev (develop branch)
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

**Prod plane** runs OpenRC services `ee-kanban` + `ee-kanban-worker` on `infra-pi-01.home:8088`, workspace `/mnt/telemetry-data/kanban`, ingress `kanban.home`. **Dev plane** runs `ee-kanban-dev` + `ee-kanban-dev-worker` on port `8089`, workspace `/mnt/telemetry-data/kanban-dev`, ingress `kanban-dev.home` with an amber DEV banner.

Persistence is handled by committing OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`.

### Self-Healing PR Pipeline

1. **Escalation & Snapshot** — Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify `project` vs `harness`. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts dev services via scoped sudoers, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge** — Opens a PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review on GitHub, merge to `main`, pull on `ai-master`, deploy `target_env=prod`.

### Diskless Alpine Gotchas

- **OpenRC `HOME` unset**: Background processes fail with `exit status 255`. Fix: store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` flags.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause exit code `1`/`255`. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: The remote command string matches its own process. Fix: pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.

### Pi-hole DNS Configuration

Pi-hole v6 `dns.hosts` output uses unquoted bracketed items that break `json.loads()`. Fix: strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

### Caddy & Ansible Template Conflicts

Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for programmatic editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:41 PM EST.*
