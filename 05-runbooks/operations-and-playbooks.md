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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of SSH-ing to `sandbox-pi` (`192.168.1.99`).

**Verified connection pattern:**

| Node | Role | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | `local` |
| `sandbox-pi` (`192.168.1.99`) | ARM64 test target | SSH |
| `appliance-pi` (`192.168.1.167`) | Alpine appliance | SSH |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox targets. Always verify connectivity with `ansible -i <inventory> <group> -m ping` before running new playbooks.

### Hardware Abstraction

`profile_infra.yaml` is parsed by `_wiki_planner.py` to generate per-node wiki pages. The file declares roles and intended services per node but must never contain hardware-specific identifiers. This keeps playbooks portable across hardware swaps and re-imaging events.

### Module Gotchas

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, avoid port `8080` (occupied by a `python3` service); use `8088` instead.
- On Alpine targets (`appliance-pi`), use `community.general.apk` and `ansible.builtin.service` (OpenRC, no `systemd`).
- Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors — use `ansible -m script` or `blockinfile` instead.

## Deployment & Wiring

### Running Playbooks

Standard invocation:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/<playbook>.yml --check --diff
```

The `--check --diff` dry-run is mandatory before applying changes to production nodes. For OtterWiki migrations specifically, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with the check run before executing.

### Service Bring-Up Patterns

For container-based services (e.g., EE Kanban on `infra-pi-01.home:8088`):

1. Store deploy keys on persistent mounts (`/mnt/telemetry-data/`).
2. Stream project files via `tar --exclude=.git -cf - . | ssh ... tar -xf -` to avoid read-only `.git/objects` permission errors.
3. Launch background processes with `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL)` — avoid `pkill -f` self-termination.
4. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` with `ansible.builtin.uri`.

### Known Hosts & Key Rotation

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Scout & Surgeon Workflow

For code edits across the cluster:

1. Invoke `scout_and_surgery(repo="...", task="<spec>")`.
2. The pipeline maps contracts on `orin-nano`, scouts on `z170n`, drafts on `agx-orin`.
3. A unified diff is staged for human approval (`Approve & Apply Patch`) before any file is modified.

### Operational Runbook Structure

Runbooks live under `docs/` in the IaC repo and are watched by `_wiki_planner.py`. Each runbook covers a specific service lifecycle (deploy, migrate, teardown). The planner auto-generates wiki pages from these documents plus `profile_infra.yaml` node definitions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`). |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick installed on a motherboard. |
| **NIC** | Network Interface Controller — a network adapter (identified by names like `enp9s0` or `eth0`). |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes configuration to multiple remote nodes (spokes). |
| **`--check --diff`** | Ansible flags for a dry run that shows what *would* change without making changes. |
| **`host_vars`** | Per-host variable files in Ansible that override group-level settings — a common source of silent misconfiguration. |
| **Flux-Resilient Standard** | The homelab rule that mutable hardware identifiers must never be hardcoded, keeping configs portable across hardware changes. |
| **Scout & Surgeon** | A 3-tier distributed AST editing pipeline: scout targets, draft edits, then apply after human approval. |
| **`delegate_to: localhost`** | Ansible directive to run a task on the control node instead of the target — used for HTTP verification from `ai-master`. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:05 AM EST.*
