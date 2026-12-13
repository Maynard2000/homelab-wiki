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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: stale `host_vars` files (e.g., `host_vars/sandbox-pi.yml` with `ansible_connection: local`) silently override `hosts.yml` and cause playbooks to execute locally on `ai-master` instead of the intended remote node. Always verify with `ansible -i <inventory> <group> -m ping` before running new playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Port `8080` occupied; use `8088` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `apk` + `service` |

### Flux-Resilient Playbook Standard

Never hardcode mutable hardware state — RAM size, DIMM counts, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal edit slices |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Search/replace hunks |

Verification runs on `ai-master` → `orin-nano` in a temp directory (`/tmp/raphael_surgery_*`). Patches that introduce syntax errors are rejected. Verified diffs are written to `~/lab-runner/.pending_tools/` and require explicit **Approve & Apply Patch** in the web UI before touching live files.

## 3. Deployment & Wiring

### Ports & Services

| Service | Port | Notes |
|---|---|---|
| Nginx (sandbox test) | `8088:80` | Avoid `8080` on `.99` |
| Scout (z170n) | `8080` | Qwen2.5-Coder-14B |
| Surgeon (agx-orin) | `8080` | Qwen2.5-32B |
| Mapper (orin-nano) | `8003` | AST map endpoint |

### SSH & Known Hosts

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Playbook Execution Patterns

```bash
# Dry-run with diff
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff

# Sandbox ping test
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Migration Runbook (OtterWiki Example)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads

### Docker Module Usage

Always use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` format. Check `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### Ticket Hygiene

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer between nodes. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes configuration to all other nodes (spokes). |
| **`host_vars`** | Ansible mechanism for per-host variable overrides; takes precedence over group vars and inventory defaults. |
| **`delegate_to`** | Ansible keyword that runs a task on a different host than the current play target. |
| **`--check --diff`** | Ansible flags for dry-run mode: `--check` simulates without changes, `--diff` shows what would change. |
| **Scout & Surgeon** | Multi-stage AI pipeline that maps code structure, identifies minimal edits, generates patches, and gates them behind human approval. |
| **`profile_infra.yaml`** | Declarative YAML file describing node roles and intended services; must not contain mutable hardware state

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:19 AM EST.*
