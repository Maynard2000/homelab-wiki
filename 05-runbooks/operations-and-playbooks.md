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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml`** — a stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the target Pi. Always audit both files before running playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Port `8080` taken; use `8088` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `apk` + `service` |

### Flux-Resilient Playbook Standard

A core rule: **never hardcode mutable hardware state** — RAM size, DIMM counts, GPU model, `/dev/sd*` or `/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline runs across three inference nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

Verified diffs are staged to `~/lab-runner/.pending_tools/` and require explicit **Approve & Apply Patch** in the web UI before any file is modified.

## 3. Deployment & Wiring

### SSH & Connectivity

All Ansible connections use SSH with the key `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Pre-Flight Checks

Before running any playbook against sandbox nodes:

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and correct `ansible_connection` mode. On `sandbox-pi`, always run `ss -tulpn` before assigning container ports to avoid conflicts (e.g., port `8080` is occupied by a `python3` service).

### Playbook Execution Patterns

- **Dry-run verification:** `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml --check --diff`
- **Docker modules:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification:** Delegate endpoint checks to `localhost` (`ai-master`) via `delegate_to: localhost` to verify end-to-end LAN reachability.
- **Alpine targets:** Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management.

### Migration Runbook (OtterWiki Example)

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly

### Ticket & Change Tracking

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Large tool outputs are spooled with secret redaction to prevent credential leakage in logs.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data format used for Ansible inventories and configs |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **Hub-and-spoke** | Architecture where one central node (hub) controls and pushes configuration to all other nodes (spokes) |
| **`host_vars`** | Ansible mechanism for per-host variable overrides; takes precedence over group-level settings |
| **`delegate_to`** | Ansible directive that runs a task on a different host than the current play target |
| **`--check --diff`** | Ansible flags for dry-run mode — shows what *would* change without making actual modifications |
| **Scout & Surgeon** | Multi-stage AI pipeline that maps code (AST), identifies minimal edit slices, generates patches, and gates them behind human approval |
| **`profile_infra.yaml`** | Declarative YAML file describing node roles and intended services — must not contain mutable hardware state |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:58 AM EST.*
