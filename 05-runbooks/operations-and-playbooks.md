# Ansible Deployment & Operational Runbooks

## 1. Purpose & Architecture

The homelab uses **Ansible** as its primary configuration management and deployment engine. All playbooks live under `~/homelab-iac/playbooks/` and target a heterogeneous fleet of ARM64 and x86 nodes — from Raspberry Pis to NVIDIA Jetson Orin modules. The architecture follows a **hub-and-spoke** model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing playbooks over SSH to every managed host.

Two distinct deployment tiers exist:

- **Production nodes** — managed via `~/homelab-iac/inventory.ini` with full systemd-based services.
- **Sandbox nodes** — `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) use a separate inventory at `~/.hermes/inventories/sandbox/hosts.yml` with stricter constraints (ARM64-only images, Alpine/OpenRC on `appliance-pi`).

A persistent engineering log (`docs/LESSONS.md`) records every deployment mistake and verified fix, creating an institutional memory that prevents repeat failures.

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible's reach into code editing. It uses a 3-tier execution model across `orin-nano`, `z170n`, and `agx-orin` to map ASTs, scout minimal edit slices, and generate verified search/replace hunks — all gated behind human approval before any file is touched.

## 2. Configuration & Components

### Inventory Structure

| Inventory | Path | Target Nodes |
|---|---|---|
| Production | `~/homelab-iac/inventory.ini` | All homelab hosts |
| Sandbox | `~/.hermes/inventories/sandbox/hosts.yml` | `.99`, `.167` |

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently caused playbooks to execute on `ai-master` instead of the intended remote node. Always audit both files before running playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`.99`) | ARM64 Linux | Port `8080` taken; use `8088` |
| `appliance-pi` (`.167`) | Alpine / OpenRC | No `systemd`; use `apk` + `ansible.builtin.service` |

### Flux-Resilient Hardware Standard

Never hardcode mutable hardware state — RAM size, DIMM counts, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline spans five stages across three nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and require explicit **Approve & Apply Patch** via the web UI before any file is modified.

## 3. Deployment & Wiring

### SSH & Connectivity

All Ansible connections use SSH with the key `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Running Playbooks

Always verify connectivity before executing:

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

For production playbooks with dry-run validation:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### Port Assignments & Service Wiring

- **`sandbox-pi` (`.99`):** Port `8080` is occupied by a `python3` service. Sandbox containers must use `8088:80` or higher. Always check `ss -tulpn` before assigning ports.
- **Docker modules:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification:** Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability from the control node.

### Migration Runbook Pattern (OtterWiki Example)

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Validate with `--check --diff`, apply, then verify `http://wiki.home` loads correctly

### Operational Guardrails

- Always mark resolved tickets as `"closed"` in `tickets.json` to maintain accurate status tracking.
- Large tool output is spooled and secrets are redacted before logging.
- `appliance-pi` uses `community.general.apk` for package management and `ansible.builtin.service` for OpenRC service control.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used to analyze and manipulate files programmatically |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used in Ansible inventories |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **Hub-and-Spoke** | Architecture where one central node (hub) pushes configuration to all remote nodes (spokes) |
| **`host_vars`** | Ansible mechanism for per-host variable overrides; takes precedence over group and inventory-level settings |
| **`--check --diff`** | Ansible flags for dry-run mode — simulates changes and shows diffs without applying them |
| **`delegate_to`** | Ansible keyword that runs a task on a different host than the current play target |
| **`rsync -aHAX --numeric-ids`** | Archive-mode file sync preserving hard links, ACLs, extended attributes, and numeric UID/GID |
| **Scout & Surgeon** | Multi-stage AI pipeline that maps code (AST), identifies minimal edit slices, generates patches, and gates them behind human approval |
| **Flux-Resilient** | Design principle: never hardcode hardware-specific values that may change between reboots or migrations |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:59 AM EST.*
