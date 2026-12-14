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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of reaching `sandbox-pi` (`192.168.1.99`) over SSH.

**Verified connection pattern:**

| Node | Role | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | `local` |
| `sandbox-pi` (`192.168.1.99`) | ARM64 test target | SSH |
| `appliance-pi` (`192.168.1.167`) | Alpine appliance | SSH |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are confirmed on both Pi targets. Always verify connectivity before running playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Module Selection

- **Alpine Linux targets** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` is available.
- **Docker containers**: Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which does not exist). Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification**: Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability from the control node.

### Port Conventions

Port `8080` on `sandbox-pi` (`192.168.1.99`) is reserved by an existing `python3` service. Sandbox staging uses port `8088:80` instead. Always run `ss -tulpn` on a target before assigning new ports.

### `profile_infra.yaml`

This file declares node roles and intended services. It is parsed by `_wiki_planner.py` to generate per-node wiki stubs and by `iac_gate.py` for inventory validation. The file must never contain hardware-specific mutable state — only logical role assignments.

## Deployment & Wiring

### Playbook Execution

Run playbooks from `ai-master` against the inventory:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/<playbook>.yml --check --diff
```

Use `--check --diff` for dry runs before applying changes.

### OtterWiki Migration Procedure

1. **Stop** the container on the source node: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`
4. **Verify** with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly

### EE Kanban Deployment

The `ee-kanban` service deploys onto diskless Alpine (`infra-pi-01.home:8088`) backed by `/mnt/telemetry-data/kanban`. Key operational lessons:

- **OpenRC `HOME` issue**: Background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.
- **Git directory copying**: `scp -r` fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill` can match its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format. Strip brackets, split on commas, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.
- **Caddy `{uri}` in Ansible**: Inline `-a` strings containing `{uri}` trigger Jinja2 errors. Use `ansible -m script` or `blockinfile` instead.

### SSH Key Rotation

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Scout & Surgeon Workflow

When editing code or UI files in `lab-runner` or `homelab-iac`, invoke `scout_and_surgery(repo="...", task="<spec>")`. The pipeline maps contracts on `orin-nano`, scouts on `z170n`, drafts on `agx-orin`, and presents a unified diff for human approval (`Approve & Apply Patch`) before any file is modified on disk.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used for Ansible inventories and configs |
| **UID/GID** | User ID / Group ID — numeric identifiers that control file ownership on Linux |
| **OpenRC** | A dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **`apk`** | Alpine Package Keeper — the package manager for Alpine Linux |
| **`rsync`** | A file synchronization tool that transfers only changed data, preserving permissions and attributes |
|

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:12 AM EST.*
