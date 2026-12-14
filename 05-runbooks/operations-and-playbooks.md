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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote hosts. A stale `host_vars/sandbox-pi.yml` file with `ansible_connection: local` once silently overrode `hosts.yml` and caused playbooks to execute on `ai-master` instead of the intended target.

**Verified working pattern:** Always run `ansible -i <inventory> <group> -m ping` before executing new staging playbooks.

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab` for passwordless access. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node Profiles

| Node | OS / Arch | Role |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Container staging |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | Edge appliance |

### Module & Collection Pitfalls

- Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
- Docker port mappings follow `HOST:CONTAINER` order.
- On `sandbox-pi`, avoid port `8080` (occupied by a `python3` service); use `8088` instead.
- On Alpine nodes (`appliance-pi`), use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services — there is no `systemd`.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` to confirm LAN reachability.

### `profile_infra.yaml`

This file declares roles and intended services per node. It is parsed by `_wiki_planner.py` to generate per-host wiki stubs. The structure supports both dict-keyed and list-of-dicts formats for the `nodes` key.

## Deployment & Wiring

### Running Playbooks

Standard invocation:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/<playbook>.yml --check --diff
```

The `--check --diff` dry-run is mandatory before applying changes to production nodes.

### Service Migration (OtterWiki Example)

1. **Stop** the container on the source node: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. **Verify** with `--check --diff`, then apply. Confirm `http://wiki.home` loads correctly before decommissioning the old host.

### EE Kanban Deployment Gotchas

| Problem | Fix |
|---|---|
| OpenRC `HOME` unset, SSH fails | Store keys on persistent mount, pass `-o StrictHostKeyChecking` |
| `scp -r` fails on `.git/objects` | Stream via `tar --exclude=.git \| ssh tar -xf -` |
| `pkill -f` self-terminates SSH | Filter `int(p) != os.getpid()`, use `start_new_session=True` |
| Pi-hole v6 `dns.hosts` unquoted | Strip brackets, split on comma, write JSON array |
| Caddy `{uri}` in Ansible `-a` | Use `ansible -m script` or `blockinfile` instead |

### Scout & Surgeon Workflow

Invoke via `scout_and_surgery(repo="...", task="<spec>")`. The pipeline distributes work across three nodes:

1. **`orin-nano`** — maps AST and Web contracts.
2. **`z170n`** — scouts target code slices.
3. **`agx-orin`** — drafts verified edits, stages unified diff.

No file is modified on disk until a human approves the patch via the `Approve & Apply Patch` action.

### Documentation & Runbook Structure

Runbooks live under `docs/` in the IaC repo. The `_wiki_planner.py` tool watches `docs/` and generates wiki stubs for each service subject and infrastructure node, keeping operational documentation in sync with the live inventory.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`). |
| **UID/GID** | User ID / Group ID — numeric identifiers that control file ownership on Linux. |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes config to many edge nodes (spokes). |
| **`--check --diff`** | Ansible flags for a dry run that shows what *would* change without making changes. |
| **`delegate_to`** | Ansible keyword to run a task on a different host than the playbook target. |
| **Flux-Resilient Standard** | Rule that mutable hardware details (RAM, disk paths, NIC names) must never be hardcoded. |
| **`apkovl`** | Alpine Linux overlay archive — a persistent layer for diskless Alpine installations. |
| **`rsync -aHAX --numeric-ids`** | Archive-mode sync preserving hard links, ACLs, xattrs, and raw numeric UIDs/GIDs. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:38 AM EST.*
