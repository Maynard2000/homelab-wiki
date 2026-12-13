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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override inventory-level settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of SSH-ing to `sandbox-pi`. Always verify no orphaned `host_vars` exist after inventory restructuring.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Port `8080` reserved; use `8088` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `community.general.apk` |

### Flux-Resilient Playbook Standard

Never hardcode mutable hardware state — RAM size, DIMM count, GPU model, `/dev/sd*` or `/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline operates across three inference nodes:

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

Verified diffs are staged to `~/lab-runner/.pending_tools/` and require explicit **Approve & Apply Patch** via the web UI before touching live files.

## 3. Deployment & Wiring

### SSH & Connectivity

All Ansible connections use SSH with the key `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. Before running any playbook, verify connectivity:

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

If a host key changes (e.g., after reimaging), remove the stale entry on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Port Management

- **Avoid port `8080`** on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`.
- Docker port mappings use `HOST:CONTAINER` syntax (e.g., `8088:80`).
- Always check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` using `delegate_to: localhost` with `ansible.builtin.uri`.

### Playbook Execution Patterns

Dry-run with check and diff before applying:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

For container deployments, use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which does not exist).

### Migration Runbook (OtterWiki Example)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly

### Ticket Hygiene

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Large tool outputs are spooled and secrets are redacted automatically.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data format used for Ansible inventories and configs |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **Hub-and-spoke** | Architecture where one central node (hub) controls and pushes config to all others (spokes) |
| **`host_vars`** | Ansible mechanism for per-host variable overrides; takes precedence over group/inventory vars |
| **`delegate_to`** | Ansible directive to run a task on a different host than the current play target |
| **`--check --diff`** | Ansible flags for dry-run mode that show what *would* change without making changes |
| **Scout & Surgeon** | Multi-stage AI pipeline that maps code (AST), identifies minimal edits, generates patches, and gates them behind human approval |
| **Flux-resilient** | Design principle: never hardcode hardware-specific values that may change between reboots or reimaging |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:03 PM EST.*
