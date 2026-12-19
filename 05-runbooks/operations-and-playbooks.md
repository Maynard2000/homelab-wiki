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

**Verified pre-flight pattern:**

```bash
ansible -i inventory.ini <group> -m ping
```

Always run this before executing any new or staging playbook.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | No `systemd`; use `apk` |
| `infra-pi-01` | Alpine/OpenRC | Diskless; `apkovl` overlay |

- **`appliance-pi`**: Uses `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` is available.
- **`sandbox-pi`**: Port `8080` is occupied by an existing `python3` service. Use `8088` or higher for sandbox staging. Always check `ss -tulpn` before assigning ports.
- **Docker modules**: Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist. Port mappings follow `HOST:CONTAINER` syntax.

### SSH Key Management

All nodes authenticate via `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### EE-Kanban Deployment

The EE-Kanban service runs a dual-instance architecture on `infra-pi-01`:

| Instance | Port | Branch | Ingress |
|---|---|---|---|
| Prod | `8088` | `main` | `kanban.home` |
| Dev | `8089` | `develop` | `kanban-dev.home` |

**Deployment commands** (from `~/homelab-iac`):

```bash
# Deploy Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev`, all committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Self-Healing PR Pipeline

The automated RCA (Root Cause Analysis) loop operates as follows:

1. **Escalation & Snapshot**: Tasks hitting `3/3 ESCALATED` trigger `worker.py` to classify the bug. Harness bugs freeze project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
2. **Branch & Unit Tests**: `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
3. **Live Dev Replay Gate**: Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
4. **Pull Request & Human Merge**: Opens a PR on GitHub via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Review, merge to `main`, pull on `ai-master`, and deploy `target_env=prod`.

## Deployment & Wiring

### Port Assignments

| Service | Host | Port |
|---|---|---|
| EE-Kanban Prod | `infra-pi-01` | `8088` |
| EE-Kanban Dev | `infra-pi-01` | `8089` |
| Sandbox staging | `sandbox-pi` | `8088` |
| SSH prototype | `sandbox.home` | `8095` |

### Common Deployment Gotchas

- **Caddy `{uri}` in Ansible**: Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **Diskless Alpine `HOME`**: OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.
- **`scp -r` on `.git` directories**: Overwriting read-only `.git/objects/*` (`0444`) fails. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill -f` can match its own SSH shell. Filter by PID (`int(p) != os.getpid()`) and launch with `subprocess.Popen(..., start_new_session=True)`.

### HTTP Verification Pattern

Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` with `ansible.builtin.uri` to confirm end-to-end LAN reachability after deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:26 AM EST.*
